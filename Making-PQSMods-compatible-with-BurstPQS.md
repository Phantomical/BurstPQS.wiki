This page explains how to write a BurstPQS adapter for an existing PQSMod.

BurstPQS changes quite a bit about how PQS quads are built. To make things work, you will need to write adapters that bridge between your PQSMod and what BurstPQS expects. By doing so, however, you will get a bunch of benefits:
* The actual work of building PQS quads (evaluating noise, reading from textures, etc.) happens on a background thread, and multiple can be run in parallel.
* The compute jobs that actually build the quad can be easily burst-compiled to get another ~6x performance improvement.

Not all PQSMods need to be adapted. You only need to write an adapter if:
* the mod overrides `OnVertexBuildHeight`,
* the mod overrides `OnVertexBuild`,
* the mod needs to pass state between `OnQuadPreBuild` and `OnQuadBuilt` or `OnMeshBuilt`, or,
* (optionally) the mod assigns mesh channels in `OnMeshBuilt`.

Other PQSMods will work with BurstPQS without needing to make any changes.

> [!NOTE]
> This guide expects you to have a little bit of familiarity with writing PQSMods for KSP. My main goal with it is to show how to make existing PQSMods work with BurstPQS so it does not cover how to write a `PQSMod` to start.
>
> With that being said, there's a good chance that you will learn a bit about PQS works in KSP anyway if you read this.

## Writing a BatchPQSMod Adapter
For the rest of this section I will be using this PQSMod
```cs
class PQSMod_Example : PQSMod
{
    public double offset = 5.0;
    public float colorMult = 0.5f;

    public override void OnVertexBuildHeight(PQS.VertexBuildData data)
    {
        data.vertHeight += offset;
    }

    public override void OnVertexBuild(PQS.VertexBuildData data)
    {
        data.vertColor *= colorMult;
    }
}
```

If you configure a planet to use this PQSMod when BurstPQS is installed you will get a warning in the log that looks like this
```
[BurstPQS] PQSMod PQSMod_Example is not supported by BatchPQS
[BurstPQS] BatchPQS not supported for surface <blah>. Falling back to regular PQS.
```

This is BurstPQS telling you that it doesn't know how to handle `PQSMod_Example`, so it will instead build all the terrain on the main thread. To make it work we'll have to write a `BatchPQSMod` that adapts `PQSMod_Example` into something BurstPQS knows how to work with.

A simple adapter looks like this:
```cs
using BurstPQS;

[BatchPQSMod(typeof(PQSMod_Example))
class BatchPQSMod_Example : BatchPQSMod<PQSMod_Example>
{
    public BatchPQSMod_Example(PQSMod_Example mod) : base(mod) { }
}
```

There are a couple of moving parts here to cover before we move on.
* The class declaration:
  ```cs
  class BatchPQSMod_Example : BatchPQSMod<PQSMod_Example>
  ```
  You declare a BatchPQSMod by inheriting from `BatchPQSMod<T>`. It will take care of holding onto a reference to the PQSMod and forwarding `OnQuadPreBuild` and `OnQuadBuilt` to original mod unless you override them.
* The constructor:
  ```cs
  public BatchPQSMod_Example(PQSMod_Example mod) : base(mod) { }
  ```
  BurstPQS expects there to be a public constructor that takes the original PQSMod. This will be used to create the BatchPQSMod during setup. If you don't have this you'll get an error during setup and your BatchPQSMod will not be used.
* The attribute:
  ```cs
  [BatchPQSMod(typeof(PQSMod_Example)]
  ```
  This tells BurstPQS that this class a BatchPQSMod adapter for `PQSMod_Example`.

> [!WARNING]
> BurstPQS only looks for BatchPQSMods in assemblies that have a `KSPAssemblyDependency` on BurstPQS. You need to make sure to add one
> for your mod dll or else your adapters will not be found. See [Recommended Project Structure](#recommended-project-structure) for
> more details.

If you use the BatchPQSMod adapter we wrote above you'll should see that the there are no longer any log messages about unsupported BatchPQS mods. You might also have noticed that the mod doesn't... actually seem to be having any effects? The problem is BurstPQS expects our adapter to reimplement `OnVertexBuildHeight` and `OnVertexBuild` but we haven't done that yet. How do we do that? Let's see!

To implement these we actually need to define a new struct. Let's add it to our adapter class:
```diff
     public BatchPQSMod_Example(PQSMod_Example mod) : base(mod) { }

+    public override void OnQuadPreBuild(PQ quad, BatchPQSJobSet jobSet)
+    {
+        base.OnQuadPreBuild(quad, jobSet);
+
+        jobSet.Add(new BuildJob
+        {
+            offset = Mod.offset,
+            colorMult = Mod.colorMult
+        });
+    }
+
+    struct BuildJob
+    {
+       public double offset;
+       public double colorMult;
+    }
 }
```
Here we add the struct and also register it with BatchPQS. BurstPQS will build multiple quads at the same time, so this struct gives you a way to store any state that needs to be tied to the individual quad.

We still haven't added any behaviours for `BuildJob`. Let's add that now:
```diff
-    struct BuildJob
+    struct BuildJob : IBatchPQSHeightJob, IBatchPQSVertexJob
     {
         public double offset;
         public float colorMult;
 
+        public void BuildHeights(in BuildHeightsData data)
+        {
+            for (int i = 0; i < data.VertexCount; ++i)
+                data.vertHeight[i] += offset;
+        }
+
+        public void BuildVertices(in BuildVerticesData data)
+        {
+            for (int i = 0; i < data.VertexCount; ++i)
+                data.vertColor[i] *= colorMult;
+        }
     }
```

The way that you implement BurstPQS methods for your job struct is by implementing specific traits exposed by BurstPQS. There are a couple of these that you can implement, in our case we need [`IBatchPQSHeightJob`] and [`IBatchPQSVertexJob`].

[`IBatchPQSHeightJob`]: https://github.com/Phantomical/BurstPQS/blob/main/src/BurstPQS/IBatchPQSJob.cs#L44
[`IBatchPQSVertexJob`]: https://github.com/Phantomical/BurstPQS/blob/main/src/BurstPQS/IBatchPQSJob.cs#L66

The way that these work is a little different from how it works in stock. Stock KSP will set up one vertex, call `OnVertexBuildHeight` for every PQSMod, then call `OnVertexBuild` for every PQSMod, and then finally store the vertex data in arrays for later. While this is pretty good for avoiding allocations, it is quite inefficient in basically every other way.

By contrast, BurstPQS works by processing all the vertices for a quad at once. So it calls `BuildHeights` on each job struct with _all_ the vertices for the quad, then it calls `BuildVertices` for each job struct, again with all the vertices. This means that you need to implement the loops yourself, but it also means that there is a lot less overhead. This is especially true once you bring burst-compilation into the picture. We'll cover that in a later section.

Anyways, if you have been following along then you should have this:
```cs
[BatchPQSMod(typeof(PQSMod_Example))]
class BatchPQSMod_Example(PQSMod_Example mod) : BatchPQSMod<PQSMod_Example>(mod)
{
    public override void OnQuadPreBuild(PQ quad, BatchPQSJobSet jobSet)
    {
        base.OnQuadPreBuild(quad, jobSet);

        jobSet.Add(new BuildJob
        {
            offset = Mod.offset,
            colorMult = Mod.colorMult
        });
    }

    struct BuildJob : IBatchPQSHeightJob, IBatchPQSVertexJob
    {
        public double offset;
        public float colorMult;

        public void BuildHeights(in BuildHeightsData data)
        {
            for (int i = 0; i < data.VertexCount; ++i)
                data.vertHeight[i] += offset;
        }

        public void BuildVertices(in BuildVerticesData data)
        {
            for (int i = 0; i < data.VertexCount; ++i)
                data.vertColor[i] *= colorMult;
        }
    }
}
```

It is admittedly not a very useful PQSMod, but it does show you most of the moving parts.

The rest of this page is meant to be more of a cookbook. It will show you how to implement common things that you will run into when adding support for more involved PQSMods.

## Burst Compilation
In some ways this is the headline feature of BurstPQS. It is even in the name! There are some restrictions you need to follow in order for your code to be burst-compatible, but BurstPQS is designed to make this straightforward.

> [!NOTE]
> #### Making Your Code Burst-Compatible
> Burst requires a special dialect of C# that they call HPC#. It restricts what you can do, but the trade-off is that it can be compiled
> directly to native code which is usually 5-10x faster.
>
> The main things you cannot do in burst-compiled code are:
> * Use any managed type - no classes, no strings, no managed arrays, etc.
> * Catch or throw exceptions - throwing will instantly crash KSP with a message, catches are just compiled out
>
> Usually, following this isn't too hard. You can use `NativeArray`s instead of arrays and BurstPQS provides helpers for the more common
> types. These will be shown later.
>
> You can see the full list of what is supported by burst here: https://docs.unity3d.com/Packages/com.unity.burst@1.7/manual/docs/CSharpLanguageSupport_Types.html

To actually compile your code using burst all you need to do is to stick a `[BurstCompile]` attribute on both your BatchPQSMod adapter class and the job struct:
```cs
using BurstPQS;
using Unity.Burst;

[BurstCompile]
[BatchPQSMod(typeof(PQSMod_Example))]
class BatchPQSMod_Example
{
    // ...

    [BurstCompile]
    struct BuildJob : IBatchPQSHeightJob, IBatchPQSVertexJob
    {
        // ...
    }
}
```

## Available Callback Functions
Above, you saw [`IBatchPQSHeightJob`] and [`IBatchPQSVertexJob`]. These aren't the only ones available! 

Check out [Build Job Interfaces & Ordering](https://github.com/Phantomical/BurstPQS/wiki/Build-Job-Interfaces-&-Ordering) for a list of all available interfaces you can implement along with when and where they are called.

## Recommended Project Structure
If you add a `KSPAssemblyDependency` on BurstPQS directly to your main mod dll then you will have a hard dependency on BurstPQS. This is unnecessary, and I don't recommend it. Instead, create a second dll called `YourMod.BurstPQS.dll` and make it have a dependency on both your mod and `BurstPQS`.

Basically, you end up with something that looks like this:
* `YourMod.dll` - Your regular mod code
  * `[assembly: KSPAssembly("YourMod", <version>)]`
* `YourMod.BurstPQS.dll` - BurstPQS-related code
  * `[assembly: KSPAssembly("YourMod.BurstPQS", <version>)]`
  * `[assembly: KSPAssemblyDependency("YourMod", <version>)]`
  * `[assembly: KSPAssemblyDependency("BurstPQS", <burstpqs version>)]`

This way, if BurstPQS is not installed then `YourMod.BurstPQS.dll` will not be loaded and everything works the same as it would before. If it is, however, then `YourMod.BurstPQS.dll` gets loaded, BurstPQS picks up the BatchPQSMod adapters you have defined and they automatically get used.

You can use [KSPBuildTools](https://github.com/KSPModdingLibs/KSPBuildTools) to automatically generate most of these attributes without you needing to manually define them.

## Managing Native Resources
You will frequently find that you have unmanaged resources that you need to explicitly dispose of. BurstPQS makes this easy: implement `IDisposable` on your job struct and it will be called after the quad build has completed:
```cs
class BatchPQSMod_Example
{
    struct BuildJob : IDisposable
    {
        public void Dispose()
        {
            // ...
        }
    }
}
```

## Accessing MapSOs
At some point your PQSMod might need to access a texture. In stock, this is done through the `MapSO` type. Throughout the KSP modding ecosystem there are a number of different derived variants. `MapSO` is also a class so it is not burst-compatible by default, not to mention derived classes may not even be safe to call from a background thread.

Solving this is hard. That's why BurstPQS takes care of it for you! [`BurstMapSO`] is the answer here. It takes care of finding the appropriate concrete struct, exposes all the `MapSO` methods you would normally use, and is also burst-compatible.

Here's how this looks for the adapter of [`PQSMod_VertexHeightMap`](https://github.com/Phantomical/BurstPQS/blob/main/src/BurstPQS/Mod/VertexHeightMap.cs):
```cs
using BurstPQS;
using BurstPQS.Map;

[BurstCompile]
[BatchPQSMod(typeof(PQSMod_VertexHeightMap))]
public class VertexHeightMap(PQSMod_VertexHeightMap mod) : BatchPQSMod<PQSMod_VertexHeightMap>(mod)
{
    public override void OnQuadPreBuild(PQ quad, BatchPQSJobSet jobSet)
    {
        base.OnQuadPreBuild(quad, jobSet);

        jobSet.Add(
            new BuildHeightsJob
            {
                heightMap = BurstMapSO.Create(mod.heightMap),
                heightMapOffset = mod.heightMapOffset,
                heightMapDeformity = mod.heightMapDeformity,
            }
        );
    }

    [BurstCompile]
    struct BuildHeightsJob : IBatchPQSHeightJob, IDisposable
    {
        public BurstMapSO heightMap;
        public double heightMapOffset;
        public double heightMapDeformity;

        public readonly void BuildHeights(in BuildHeightsData data)
        {
            for (int i = 0; i < data.VertexCount; ++i)
            {
                data.vertHeight[i] +=
                    heightMapOffset
                    + heightMapDeformity * heightMap.GetPixelFloat(data.u[i], data.v[i]);
            }
        }

        public void Dispose()
        {
            heightMap.Dispose();
        }
    }
}
```

If you need to register your own custom MapSO adapters you can follow the guide at TODO.

[`BurstMapSO`]: https://github.com/Phantomical/BurstPQS/blob/main/src/BurstPQS/Map/BurstMapSO.cs#L628

## Accessing Texture2Ds
Similar to `MapSO`, is is unsafe to access a `Texture2D` from any threads that are not the main thread. Unity will throw an exception if you do so. To allow you to work around this BurstPQS provides [`TextureMapSO`]. `TextureMapSO.Create` takes a `Texture2D` or a KSPTextureLoader `CPUTexture2D` and gives you a [`BurstMapSO`] that returns pixel data the same way calling `Texture2D.GetPixel` would.

[`TextureMapSO`]: https://github.com/Phantomical/BurstPQS/blob/main/src/BurstPQS/Map/TextureMapSO.cs

## Passing Managed References to Later Stages
Sometimes you will need to access a managed type in the later stages. Putting it directly in your job struct would mean that you would not be able to burst-compile most of the work. To allow you to work around this BurstPQS provides the [`ObjectHandle`] type, which allows you to smuggle an unmanaged handle and then later get the actual managed object back. Just make sure to dispose of it when you are done.

Here's an example showing how to use it:
```
[BurstCompile]
public class SomeCustomScatterThing : BatchPQSMod<PQSMod_SomeCustomScatterThing>
{
    // ...

    public override void OnQuadPreBuild(PQ quad, BatchPQSJobSet jobSet)
    {
        jobSet.Add(new BuildJob { mod = new(Mod) });
    }

    [BurstCompile]
    struct BuildJob : IBatchPQSVertexJob, IBatchPQSMeshBuiltJob, IDisposable
    {
        public ObjectHandle<PQSMod_SomeCustomScatterThing> mod;
        public bool isScatterAllowed = true;

        public void BuildVertices(in BuildVerticesData data)
        {
             isScatterAllowed = true;
             for (int i = 0; i < data.VertexCount; ++i)
             {
                 if (!data.allowScatter[i])
                     isScatterAllowed = false;
             }
        }

        public void OnMeshBuilt(PQ quad)
        {
             this.mod.Target.isScatterAllowed = isScatterAllowed;
        }

        public void Dispose()
        {
            mod.Dispose();
        }
    }
}
```

[`ObjectHandle`]: https://github.com/Phantomical/BurstPQS/blob/main/src/BurstPQS/Util/ObjectHandle.cs#L12

## Noise Functions
A whole bunch of stock PQSMods use LibNoise functions. These seem to be much rarer in PQSMods from the modding ecosystem, but nonetheless BurstPQS provides burst-compatible variants of these.

The available versions are:
* [`BurstSimplex`] - Simplex noise. (Careful with this one, you need to dispose of it when done)
* [`BurstBillow`] - Billow noise.
* [`BurstPerlin`] - Perlin noise.
* [`BurstRidgedMultifractal`] - Ridged multifractal noise.
* [`BurstVoronoi`] - Voronoi noise.


[`BurstSimplex`]: https://github.com/Phantomical/BurstPQS/blob/main/src/BurstPQS/Noise/BurstSimplex.cs#L9
[`BurstBillow`]: https://github.com/Phantomical/BurstPQS/blob/main/src/BurstPQS/Noise/BurstBillow.cs#L7
[`BurstPerlin`]: https://github.com/Phantomical/BurstPQS/blob/main/src/BurstPQS/Noise/BurstPerlin.cs#L7
[`BurstRidgedMultifractal`]: https://github.com/Phantomical/BurstPQS/blob/main/src/BurstPQS/Noise/BurstRidgedMultifractal.cs#L8
[`BurstVoronoi`]: https://github.com/Phantomical/BurstPQS/blob/main/src/BurstPQS/Noise/BurstVoronoi.cs#L7

## Animation Curves
Sometimes you want to use an animation curve in a PQSMod. [`BurstAnimationCurve`] has you covered here. Be aware that constructing it is somewhat expensive, so you may want to build it once during `OnSetup` and then override `BatchPQSMod.Dispose` to clean it up at the end.

[`BurstAnimationCurve`]: https://github.com/Phantomical/BurstPQS/blob/main/src/BurstPQS/Util/BurstAnimationCurve.cs#L9

## Color Gradients
Similar to animation curves, but instead with a color gradient. [`BurstGradient`] can be used here. The same performance advice applies as with `BurstAnimationCurve` above.

[`BurstGradient`]: https://github.com/Phantomical/BurstPQS/blob/main/src/BurstPQS/Util/BurstGradient.cs#L9

