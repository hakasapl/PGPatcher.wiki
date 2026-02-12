This page gives some background on the various material types PGPatcher covers. It's not relevant unless you are curious, it's mostly a rant for me.

# Introduction

The naming of various shaders and parallax types is possibly the worst development in Skyrim modding ever, it causes confusion among even experienced users. First of all, everyone is after Parallax, but Parallax is only one rendering technique. Modern modding is capable of many other things which this guide will go over.

# Bethesda's Vanilla Parallax

Skyrim has a built-in parallax shader with no mods, but it doesn't work. [SSE Parallax Shader Fix](https://www.nexusmods.com/skyrimspecialedition/mods/31963) and early versions of [ENBSeries](http://enbdev.com/download_mod_tesskyrimse.html) fixed this shader and allowed parallax mods to start being developed in Skyrim. This is a rudimentary implementation: parallax effect only with no shadows.

# Complex Parallax

Later, [Community Shaders](https://www.nexusmods.com/skyrimspecialedition/mods/86492) and current versions of [ENBSeries](http://enbdev.com/download_mod_tesskyrimse.html) implemented what is known as "complex parallax". Complex parallax is an enhanced version of vanilla parallax which adds shadows around the parallax bumps that react to lighting. Assuming you followed the [Basic Usage Game Requirements](https://github.com/hakasapl/PGPatcher/wiki/Basic-Usage#game-requirements), any parallax mod will always be rendered using the "complex parallax" technique. Therefore, differentiating between "Complex Parallax" and "Parallax" mods on nexus is not required, they are interchangeable as there is nothing the mod author needs to change for their mod to be "complex parallax", it just happens automatically if you have the requirements.**

Some examples of complex parallax mods are:
* [Skyrim 202x](https://www.nexusmods.com/skyrimspecialedition/mods/2347)
* [Skyland landscapes - complex parallax](https://www.nexusmods.com/skyrimspecialedition/mods/86821)
* [Cathedral Landscapes - complex Parallax addon](https://www.nexusmods.com/skyrimspecialedition/mods/83847)
* [WIZKID Parallax Farmhouses](https://www.nexusmods.com/skyrimspecialedition/mods/39185)
* [HD Vanilla Landscapes](https://www.nexusmods.com/skyrimspecialedition/mods/119601)
* [Fantasia Landscapes](https://www.nexusmods.com/skyrimspecialedition/mods/107256)

# Terrain Parallax / Complex Terrain Parallax / Complex Terrain AHHHHHH

Now called "Legacy Terrain" because of the next section after this. Terrain parallax requires the height map information to be stored in the alpha layer of the diffuse texture. This breaks alpha blending on meshes, which mods like [Terrain Parallax Blending Fix](https://www.nexusmods.com/skyrimspecialedition/mods/88261) provide a bandaid fix for. like Most terrain does not use NIF files so PGPatcher does not touch it. However, some parts of terrain, such as dirt cliffs, are regular meshes and PGPatcher will patch them.

# Terrain Helper / PBR Terrain

[Terrain Helper](https://www.nexusmods.com/skyrimspecialedition/mods/143149) is a mod which allows terrain parallax to work with a discrete parallax map, much like in meshes. This solves the blending issue. This solves a lot of performance and mod development problems so it is considered the correct way for terrain parallax to be implemented as of its release. Terrain Helper works for ENB and CS. PBR terrain in Community Shaders uses a similar technique to terrain helper to accomplish the same thing, except they also allow PBR RMAOS maps in addition to parallax to be rendered on terrain.

# Complex Material

Complex parallax is still limited for these reasons:
* Does not support decals
* Does not support skinned meshes
* Blue distant LOD bug
* Doesn't fully work with NiAlpha properties
* Probably more...

Complex material is a different kind of shader that builds on the vanilla environment mapping shader. Environment mapping in vanilla skyrim allows for parts of meshes to be reflective by providing an environment mask (what controls which parts are reflective), and a cubemap (the reflection itself that gets rendered). The complex material specification extends the environment mask file (commonly named `TEXTURE_m.dds`) with three additional layers: metalness, roughness, and parallax. Because of this, environment mapping and parallax can be combined in one shader type, which is ordinarily not allowed with complex parallax.

There are already plenty of complex material mods available on Nexus such as:
* [Tomato's complex parallax material landscape](https://www.nexusmods.com/skyrimspecialedition/mods/110981)
* [Skyland complex material](https://www.nexusmods.com/skyrimspecialedition/mods/124865)
* [Dwemer pipework reworked complex material](https://www.nexusmods.com/skyrimspecialedition/mods/127415)
* [Atlantean landscape -complete- complex terrain parallax](https://www.nexusmods.com/skyrimspecialedition/mods/89542)
* [Fantasia landscapes - complex material](https://www.nexusmods.com/skyrimspecialedition/mods/128729)
* [Majestic mountains - complex material](https://www.nexusmods.com/skyrimspecialedition/mods/87547)
* [Better Dynamic snow - complex material](https://www.nexusmods.com/skyrimspecialedition/mods/115401)

# TruePBR (Community Shaders Only)

Community Shaders exclusive feature that will save us all - it does all of the above and more. See their wiki here: [TruePBR Wiki](https://github.com/doodlum/skyrim-community-shaders/wiki/True-PBR)