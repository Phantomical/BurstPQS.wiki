When you write a build job for a BatchPQSMod there are a few different interfaces you can implement in order to be run code at various stages of the pipeline for building a quad. This page documents those interfaces and when they get called.

When building a PQS quad here is what happens:
1. `BatchPQSMod.OnQuadPreBuild` is called with the `PQ` quad and registers build jobs with the `BatchPQSJobSet`
2. `BatchPQS` launches a job that takes the quad and the job set.
3. **In the quad job**
   1. The quad job initializes a `BuildHeightsData` struct with the `vertHeight`, `vertColor`, `directionFromCenter`, `u`, `v`, `sx`, `sy`, `latitude`, and `longitude` fields.
   2. The quad job calls `IBatchPQSHeightJob.BuildHeights` on all build jobs that implement `IBatchPQSHeightJob`
   3. The quad job constructs a `BuildVerticesData` from the `BuildHeightsData`, clears uvs 2-4, then sets `allowScatter` to true.
   4. The quad job calls `IBatchPQSVertexJob.BuildVertices` on all build jobs that implement `IBatchPQSVertexJob`.
   5. The quad job constructs a `BuildMeshData` and computes all the requested mesh attributes.
   6. The quad job calls `IBatchPQSMeshJob.BuildMesh` on all build jobs that implement `IBatchPQSMeshJob`.
   7. The quad job aggregates the final mesh data into a vertex buffer.
4. Later, `BatchPQS` waits for the quad job to complete
5. `BatchPQS` assigns vertices and indices to the mesh, and also fills all the cache arrays on `PQS`.
6. `BatchPQS` calls `IBatchPQSMeshBuiltJob.OnMeshBuilt` on all build jobs that implement `IBatchPQSMeshBuiltJob`.
7. `BatchPQS` calls `BatchPQSMod.OnQuadBuilt` on all `BatchPQSMod`s.
8. `BatchPQS` disposes of all build jobs that implement `IDisposable`.

## BatchPQS Job Interfaces
### `IBatchPQSHeightJob`
```
public interface IBatchPQSHeightJob
{
    void BuildHeights(in BuildHeightsData data);
}
```

Use this to compute the height of the vertex. At this stage the only output attributes you can write to are `vertHeight` and `vertColor`. 

* This method is run on a background job thread.
* This method will be burst compiled if you add `[BurstCompile]` to your job struct.

### `IBatchPQSVertexJob`
```cs
public interface IBatchPQSVertexJob
{
    void BuildVertices(in BuildVerticesData data);
}
```

Use this to compute the remaining vertex properties (`vertColor`, `uvs`, etc.). It has access to all the arrays that `IBatchPQSHeightJob` did, but also a bunch more.

* This method is run on a background job thread.
* This method will be burst compiled if you add `[BurstCompile]` to your job struct.

### `IBatchPQSMeshJob`
```
public interface IBatchPQSMeshJob
{
    void BuildMesh(in BuildMeshData data);
}
```

This gets called after the mesh attributes (vertices, colors, normals, tangents, and uvs) have been constructed. You can use it to modify those at will. There are a bunch of stock PQSMods that set mesh attributes in `OnMeshBuild`. This method is designed to allow those to happen entirely on a background thread. If you're doing things in `OnMeshBuilt` then you should likely try to move as much work as you can to this method.

* This method is run on a background job thread.
* This method will be burst compiled if you add `[BurstCompile]` to your job struct.

### `IBatchPQSMeshBuiltJob`
```
public interface IBatchPQSMeshBuiltJob
{
    void OnMeshBuilt(PQ quad);
}
```

This method is called back on the main thread after the mesh is fully built. Use it to assign back state to the actual PQSMod or to do work that needs to actually happen on the main unity thread. By default `BatchPQSMod<T>.OnQuadBuilt` calls back into `PQSMod.OnQuadBuilt`, so you can use this method to restore state that would otherwise be lost because multiple quads are being built at once. 

* This method is run on the main thread.
* This method will never be burst compiled.

### `IDisposable`
This is called once the build complete or abandoned. In some cases `OnMeshBuilt` may not be called so don't rely on it to dispose of data.

* This method is run on the main thread.
* This method will never be burst compiled.

## Passing data between different stages
Sometimes you will need to pass data between the different callback stages. You should usually use `NativeArray`s for this (or other native data structures). However, you need to be careful about which allocator you use.

* For data passed within the quad job (i.e. between `IBatchPQSHeightJob`, `IBatchPQSVertexJob`, and `IBatchPQSMeshJob`) you should use `Allocator.Temp` allocations. These are the fastest and unity will automatically free them when the job ends, so you don't need to worry about them using up too much memory.
* For data passed into or out of the quad job (from or to any other stage) you should use `Allocator.Persistent` allocations. BurstPQS currently isn't able to guarantee that the job structs are disposed of within 4 frames, so you need to use persistent allocations to be safe.

