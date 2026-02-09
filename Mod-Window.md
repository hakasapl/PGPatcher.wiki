PGPatcher has a robust system for determining which mod should be patching a given shape in a mesh. This system can be enabled by selecting any of the mod managers under the `Conflict Resolution` section of the launcher GUI. If this is not enabled PGPatcher will always patch for the best shader (PBR > CM > Parallax), which can cause issues, therefore it is highly recommended to enable this. When enabled, PGPatcher will launch a window showing relevant mods sometime in the middle of output generation.

## Why do I need to sort mods again!? I already have enough load orders to deal with!

That's fair, but the only way is for PGPatcher to have its own load order. Let me give an example. Let's say you have 4 mods which provide the following textures:
* Mod A provides `example_m.dds` <-- A complex material environment mask texture
* Mod B provides `example_p.dds` <-- A parallax height map texture
* Mod C provides `example_em.dds` <-- A complex material environment mask texture but named differently
* Mod D provides `example.json` <-- A pbr json that matches example.dds diffuse

All 4 of these mods in theory DO NOT conflict in loose files because they all have different named files and types, HOWEVER, PGPatcher has to decide what to patch from these 4 because all 4 match the diffuse texture `example.dds` and the normal texture `example_n.dds`. This is where the priority order comes in. Depending on which mod wins in that list you configure, PGPatcher will know which one to patch.

## Conflict Resolution

The mod window looks something like this:

<img width="437" height="441" alt="{A68D5F0C-6F69-4D23-B31E-D7826D177D7E}" src="https://github.com/user-attachments/assets/1e408cfd-8091-4241-baa3-7398e635231f" />

New mods (mods that PGPatcher didn't find before) show in a slight purple tint. When you select a mod, other mods highlighted in green are OVERRIDDEN by the selected mod, and vice versa with red. This is the model MO2 follows.

There are several components to this GUI.

### Mod Priority

You can drag and drop mods in the list to configure where you want them in your priority. Mods at the top win over mods below them. Alternatively, if you are a MO2 user you have the option to enable the checkbox `Lock to MO2 Loose File Order` (enabled by default). This will prevent you from dragging any mods, but it will lock the order to the order you have in MO2, which is often what users want and this is therefore enabled by default. As vortex does not use an explicit mapping like this and does not expose loose file rules at all, that option is not available for vortex users.

### Mod Enabling

Enabling a mod means that PGPatcher will use assets (usually textures or jsons) from that mod as a "patching source". For example, a parallax texture in an enabled mod will be a candidate for patching a mesh for parallax assuming texture names match. PGPatcher by default will enable every mod that has parallax, complex material, or PBR assets. You have the option of disabling any of those mods which will prevent PGPatcher from considering files in those mods when patching meshes. HOWEVER, please note that meshes included the mod will STILL BE PATCHED, only the mod cannot be a source of a mesh patch that PGPatcher does. See the `Ignoring Meshes` section below.

Vanilla mods but those that have textures or meshes are also in the list but are disabled by default. Should you wish for a vanilla texture to take precedent over an extended shader texture, you can enable the vanilla mod and prioritize it like normal.

### Ignoring Meshes

By right clicking any mod (or a selection of mods), you have the option to `Ignore Meshes`. Mods for which meshes are being ignored will be striked through in this GUI. This will prevent PGPatcher from patching any meshes from said mod. This can be useful if the mod's author is telling you not to run PGPatcher on their meshes, or they are not using best practice shader properties which PGPatcher sets, thus changing the result the original mod author intended.