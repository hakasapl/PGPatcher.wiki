In general, PGPatcher should be compatible with everything when set-up correctly. There are exceptions, but those are almost always due to the mod author shipping content that does not follow standard conventions and best practices. Mod authors should see the [Mod Authors](https://github.com/hakasapl/PGPatcher/wiki/Mod-Authors) page for details on that.

## Known Incompatibilities

* [Model Swapper](https://www.nexusmods.com/skyrimspecialedition/mods/136461) - Not technically incompatible but PGPatcher bases its patching on plugin records, which model swapper skips completely. You might get bad results if it swaps in a mesh with a certain shader type PGPatcher wasn't expecting as the mesh permutation system will not extend to this.
* [Auto Parallax](https://www.nexusmods.com/skyrimspecialedition/mods/79473) - It will interfere with PBR. It is not needed, PGPatcher does everything it did