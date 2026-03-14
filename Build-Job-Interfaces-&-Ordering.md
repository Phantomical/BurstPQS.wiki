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

