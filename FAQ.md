# Runtime Warnings

**BSA file not loaded by any active plugin or INI**

This warning indicates that ParallaxGen found a BSA file that is not loaded by `Skyrim.ini` nor a corresponding plugin. This can be ignored unless there are meshes/textures in that BSA.

**Did not find required _ textures for _**

This warning indicates that a TXST record that needs to be patched because the original shape was patched cannot be patched using the files in your load order. For example if a shape was patched for complex material, but no complex material textures match the normal/diffuse in the texture set, then this warning will be issued. In this case ParallaxGen will install a blank texture matching the correct shader so that the appearance does not break in-game. For the best results you should try to find a mod that gives assets for the indicated texture.

**Potential Texture Mismatch**

This warning is issued when a diffuse/normal in a shape comes from a different mod to the shader-specific files installed (For example _p.dds files for Parallax). Sometimes this means your loose file order is not correct, other times it is intentional and can be ignored.