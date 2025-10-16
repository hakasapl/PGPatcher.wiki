PG has a robust system for determining which mod should be patching a given shape in a mesh. This system can be enabled by selecting any of the mod managers under the `Conflict Resolution` section of the launcher GUI. If this is not enabled PG will always patch for the best shader (PBR > CM > Parallax), which can cause issues, therefore it is highly recommended to enable this.

## Why is this even needed!? I already have enough load orders to deal with!

That's fair, but this is the only way unfortunately. Let me give an example. Let's say you have 4 mods which provide the following textures:
* Mod A provides `example_m.dds` <-- A complex material environment mask texture
* Mod B provides `example_p.dds` <-- A parallax height map texture
* Mod C provides `example_em.dds` <-- A complex material environment mask texture but named differently
* Mod D provides `example.json` <-- A pbr json that matches example.dds diffuse

All 4 of these mods in theory DO NOT conflict in loose files because they all have different named files and types, HOWEVER, PGPatcher has to decide what to patch from these 4 because all 4 match the diffuse `example.dds` and the normal `example_n.dds`. This is where the priority order comes in. Depending on which mod wins in that list you configure, PGPatcher will know which one to patch.

## Conflict Resolution

Somewhere during the patching process, a new window will appear which will ask the user to sort their mods in the priority order they want. It will look something like this:

<img src="https://github.com/user-attachments/assets/32c802bf-28ea-4eb4-9bf0-1785884678e0" width="400">

New mods (mods that PGPatcher didn't find before) show in a slight purple tint. When you select a mod, other mods highlighted in green are OVERRIDDEN by the selected mod, and vice versa with red. This is the model MO2 follows.

There are several components to this GUI.

### Mod Priority

You can drag and drop mods in the list to configure where you want them in your priority. Mods at the top win over mods below them. Alternatively, if you are a MO2 user you have the option to enable the checkbox `Lock to MO2 Loose File Order`. This will prevent you from dragging any mods, but it will lock the order to the order you have in MO2, which is often what users want and this is therefore enabled by default. As vortex does not use an explicit mapping like this and does not expose loose file rules at all, that option is not available for vortex users.

### Mod Enabling

PGPatcher by default will enable every mod that has parallax, complex material, or PBR assets. You have the option of disabling any of those mods which will prevent PGPatcher from considering files in those mods when patching meshes. HOWEVER, please note that meshes included the mod will STILL BE PATCHED, only the mod cannot be a source of a mesh patch that PGPatcher does.

Vanilla mods but those that have assets show up in meshes are also in the list but are disabled by default. You should enable any of those mods where you do not have parallax/CM/PBR variants of them already in the list. This will tell PGPatcher that you don't want one of the other mods to overwrite a vanilla mod even though it is not a special shader.