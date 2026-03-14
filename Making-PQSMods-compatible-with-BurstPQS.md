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

This is BurstPQS telling you that it doesn't know how to handle `PQSMod_Example`, so it will instead build all the terrain on the main thread. To make we'll have to write a `BatchPQSMod` that adapts `PQSMod_Example` into something BurstPQS knows how to work with.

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
> BurstPQS only looks for BatchPQSMods in assemblies that have a `KSPAssemblyDependency`. You need to make sure to add one for your mod dll or else your adapters will not be found. See the TODO page for a recommended project setup.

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

> [!INFO]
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
