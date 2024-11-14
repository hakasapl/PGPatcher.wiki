# Runtime

ParallaxGen is a tool for patching meshes - so on its own you won't need any mod requirements. You just need runtime requirements. These are:

1. [.NET Runtime 8](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)
1. [VCRedist x64](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist)

In order to see the shaders that ParallaxGen patches in-game, you need to install either [Community Shaders](https://www.nexusmods.com/skyrimspecialedition/mods/86492) or [ENBSeries](http://enbdev.com/download_mod_tesskyrimse.html). We recommend Community Shaders.

# Engine

### Community Shaders Setup

In addition to community shaders, you need to install some of its modules:

1. [Dynamic Cubemaps](https://www.nexusmods.com/skyrimspecialedition/mods/112763)
1. [Complex Parallax Materials](https://www.nexusmods.com/skyrimspecialedition/mods/95134)

### ENBSeries Setup

After installing ENBSeries and a preset, you will need to open `enbseries.ini` and set the following items in the file:

1. `EnableComplexMaterial=true`
1. `EnableDynamicCubemaps=true`

# Snow

It is generally recommended to use a snow mod with ParallaxGen for the best visuals and compatibility.

If you plan on mixing parallax and complex material, you need to use either:

1. [Simplicity of Snow](https://www.nexusmods.com/skyrimspecialedition/mods/56235)
1. [Better Dynamic Snow v2](https://www.nexusmods.com/skyrimspecialedition/mods/9121)

If you are planning to run only complex material (which is highly recommended and can be accomplished easily by checking the `Upgrade Parallax to CM` option in ParallaxGen without needing to have complex material for everything) you should use [Better Dynamic Snow v3](https://www.nexusmods.com/skyrimspecialedition/mods/9121)

Why not Simplicity of Snow or BDS v2? Both of these use multipass techniquies for snow cover. This does not conform to Parallax and looks bad particularly on Parallax mountains. Using one of these mods was necessary in the past because singlepass snow is not compatible with parallax, but with ParallaxGen you can convert to complex material, which is compatible.