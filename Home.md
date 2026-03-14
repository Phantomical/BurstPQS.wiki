Welcome to the BurstPQS wiki!

BurstPQS is a mod that rewrites a significant chunk of KSP's terrain system (called the procedural quad system, or PQS, internally) so that it runs much faster than before. It is designed to allow planet mod authors to use more involved PQSMods, but also to allow players to crank up the details on the planets, all while being faster than stock KSP. By default, it should almost entirely eliminate in-game stutters when KSP makes increases the terrain detail.

If you're a user of BurstPQS all you need to do is install it and its dependencies and it should just work. If you have planets that use things that are not supported by BurstPQS then it will transparently disable itself and fall back to the old stock code, so you should not need to worry about compatibility with any existing planet packs.

The rest of this wiki is meant for modders who want to make their code compatible with BurstPQS.

* Looking to convert an existing PQSMod to work with BurstPQS? See [Making PQSMods compatible with BurstPQS](https://github.com/Phantomical/BurstPQS/wiki/Making-PQSMods-compatible-with-BurstPQS).
* Looking for deeper documentation of what callbacks are available? See [Build Job Interfaces & Ordering](https://github.com/Phantomical/BurstPQS/wiki/Build-Job-Interfaces-&-Ordering).
