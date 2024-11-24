# General

**Isn't is better for mod author's to make the meshes?**

No. Enabling shaders on meshes is entirely deterministic and you can think of it as a set of "switches" in meshes. Mod authors should only provide meshes for convenience, it will always be better to patch your own meshes with a utility like ParallaxGen so that any mesh improvement/fixes you may have get patched automatically.

# Log Messages

**BSA file not loaded by any active plugin or INI**

This warning indicates that ParallaxGen found a BSA file that is not loaded by `Skyrim.ini` nor a corresponding plugin. This can be ignored unless there are meshes/textures in that BSA.

**Did not find required ... textures for ...**

This warning indicates that a TXST record that needs to be patched because the original shape was patched cannot be patched using the files in your load order. For example if a shape was patched for complex material, but no complex material textures match the normal/diffuse in the texture set, then this warning will be issued. In this case ParallaxGen will install a blank texture matching the correct shader so that the appearance does not break in-game. For the best results you should try to find a mod that gives assets for the indicated texture.

**[Potential Texture Mismatch] Mod ... assets were used with diffuse or normal from mod .... Please verify that this is intended.**

This warning is issued when a diffuse/normal in a shape comes from a different mod to the shader-specific files installed (For example __p.dds_ files for Parallax). This can mean:
* your loose file order is not correct
* you are missing parallax/complex material textures for your winning texture mod
* the mod priorities are not set correctly in ParallaxGen, i.e. don't match the ones from your mod manager
* you have a parallax/complex material addon for a mod and thus the warning can be ignored

Some example load orders:

**Example 1 - missing parallax/complex material maps**

1. _Texture Mod 1 with parallax/complex material_
2. _Texture Mod 2_ overrides (parts of) _Texture Mod 1_

-> leads to the warning and floating textures since parallax textures of _Texture Mod 1_ are used with textures from _Texture Mod 2_

**_Solutions_**: 
* install parallax textures for _Texture Mod 2_
* don't use _Texture Mod 2_

**Example 2 - missing parallax/complex material maps**

1. _Texture Mod 1_
2. _Texture Mod 2_ overrides (parts of) _Texture Mod 1_
3. _Parallax/complex material addon for Texture Mod 1_

-> leads to the warning and floating textures since parallax textures of _Parallax addon for Texture Mod 1_ are used with _Texture Mod 2_ 

**_Solutions_**: 
* install parallax textures for _Texture Mod 2_
* don't use _Texture Mod 2_
* don't use _Parallax/complex material addon for Texture Mod 1_

**Example 3 - wrong load order in ParallaxGen**

1. _Texture Mod 1 with complex material_
2. _Texture Mod 2 with parallax_ overrides (parts of) _Texture Mod 1_

-> leads to the warning if the priorities in the conflict resolution of ParallaxGen are not set correctly

**_Solutions_**: 
* set _Texture Mod 2 with parallax_ to a higher prio than _Texture Mod 1 with complex material_ in the conflict resolution of ParallaxGen

**Example 4 - Parallax/complex material addon**

1. _Texture Mod 1_
2. _Parallax/complex material addon for Texture Mod 1_

-> leads to the warning but the warning can be ignored since the textures match
