# Runtime

ParallaxGen is a tool for patching meshes - so on its own you won't need any mod requirements. You just need runtime requirements. These are:

1. [.NET Runtime 8](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)
1. [VCRedist x64](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist)

In order to see the shaders that ParallaxGen patches in-game, you need to install either [Community Shaders](https://www.nexusmods.com/skyrimspecialedition/mods/86492) or [ENBSeries](http://enbdev.com/download_mod_tesskyrimse.html). If you want to use [True PBR](https://www.nexusmods.com/skyrimspecialedition/articles/9414) textures, only Community shaders is supported.

# Engine

### ENBSeries Setup

After installing ENBSeries and a preset, you will need to open `enbseries.ini` and set the following items in the file:

1. `EnableComplexMaterial=true`
1. `EnableDynamicCubemap=true`

# Snow

It is generally recommended to use a snow mod with ParallaxGen for the best visuals and compatibility.

### Parallax shaders
If you plan on using just parallax shaders you need to use either of these mods for the parallax effect on snowy shapes:

1. [Simplicity of Snow](https://www.nexusmods.com/skyrimspecialedition/mods/56235)
1. [Better Dynamic Snow v2](https://www.nexusmods.com/skyrimspecialedition/mods/9121)

### Complex material
Using complex material shaders is recommended over parallax shaders and can be accomplished by installing complex material mods and checking the `Upgrade Parallax to Complex Material` option in ParallaxGen. With complex material it is recommended to use [Better Dynamic Snow v3](https://www.nexusmods.com/skyrimspecialedition/mods/9121)

Why not Simplicity of Snow or BDS v2? Both of these use multipass techniquies for snow cover. The snow floats on top of the parallax effect and thus can look bad particularly on parallax mountains. Using one of these mods was necessary in the past because singlepass snow is not compatible with parallax, but with ParallaxGen you can convert to complex material, which is compatible.

### PBR
According to PBR mod authors [Better Dynamic Snow v3](https://www.nexusmods.com/skyrimspecialedition/mods/9121) should be used since Smplicity of Snow and BDS2 can cause visual issues when combined with PBR and they are not compatible with some PBR features like glint.