This page will serve as a source for description of each patcher available in PGPatcher. Also, some requriements are listed for patchers. Note that these requirements are both mesh and plugin requirements. PGPatcher treats each instance of a mesh in plugins as a **separate** patching workflow, therefore, if a certain patcher does not meet the requirements in one record but it does in another (singlepass materials is a common case where this happens), PGPatcher will patch them separately and generate duplicate meshes and redirect the relevant records. All of this happens transparently.

# Pre-Patchers

Pre-patchers are run on meshes prior to shader patchers.

### Fix Mesh Lighting (ENB Only)

This patcher will apply the techniques described in [Catnyss's article](https://www.nexusmods.com/skyrimspecialedition/articles/3589) to fix glowing meshes. This is for ENB only as CS fixes this at an engine level. When using this patcher [fixed mesh lighting](https://www.nexusmods.com/skyrimspecialedition/mods/53653?tab=description) is no longer required.

# Shader Patchers

This is the core of PGPatcher. Shader patchers are what defines the material types on any given shapes in a mesh. Note that you will likely have different mods able to patch a single shape in a mesh. This is where the [conflict viewer](https://github.com/hakasapl/PGPatcher/wiki/Mod-Priority) is useful to tell PG which mod you want to win if there is a conflict.

### Parallax

When enabled, if matching parallax maps are found, meshes will be patched for parallax. See more information about this patcher [here](https://github.com/hakasapl/PGPatcher/wiki/Supported-Shaders). This patcher is automatically enabled when the `Upgrade Parallax to Complex Material` transform patcher is enabled.

#### Requirements
* [Plugin/Mesh] Parallax map must exist with suffix which matches the diffuse or normal texture
* [Plugin] Mesh is not used as `GRAS` record type
* [Plugin] Mesh does not have single pass `MATO`
* [Mesh] Mesh does not have attached havok (`BSBehaviorGraphExtraData` block cannot exist)
* [Mesh] Shape is not skinned
* [Mesh] Shape does not have alpha property (`NiAlphaProperty` cannot be attached to shape)
* [Mesh] Shader property is of `default`, `parallax`, or `environment mapping` shader type before patching
* [Mesh] Shader property is not a decal (No `decal` or `dynamic_decal` shader flags)
* [Mesh] Shader property does not have `soft lighting`, `rim lighting`, or `back lighting` flags

#### What it Does
1. [Plugin/Mesh] Adds matching parallax height map texture to parallax slot of texture set
1. [Mesh] Sets shader property type to `parallax`
1. [Mesh] Clears `environment mapping`, `multi-layer parallax`, or `unused01` (pbr) shader flags if they exist
1. [Mesh] Sets `parallax` shader property flag
1. [Mesh] Enables vertex colors in both shape and shader

### Complex Material

When enabled, if matching complex material maps are found, meshes will be patched for complex material. PG defines a "complex material map" as an environment mask where the alpha layer is non-white for more than 50% of its pixels. See more information about this patcher [here](https://github.com/hakasapl/PGPatcher/wiki/Supported-Shaders). This patcher is automatically enabled when the `Upgrade Parallax to Complex Material` transform patcher is enabled.

#### Requirements
* [Plugin/Mesh] Complex material map must exist with suffix which matches the diffuse or normal texture. PGPatcher considers an environment mask file complex material if the alpha channel has 50% or more non-white (`255`) pixels.
* [Plugin] Mesh is not used as `GRAS` record type
* [Mesh] Shader property is of `default`, `parallax`, or `environment mapping` shader type before patching
* [Mesh] Shader property flags `anisotropic lighting` cannot be combined with any of `soft lighting`, `rim lighting`, or `back lighting`
* [Mesh] Shader property flags `soft lighting`, `rim lighting`, and `back lighting` cannot all be enabled
* [Plugin/Mesh] Single-pass MATO and shader property flags `soft lighting`, `rim lighting`, or `back lighting` cannot exist together

#### What it Does
1. [Plugin/Mesh] Sets matching complex material texture to environment mask slot of texture set
1. [Plugin/Mesh] Sets dynamic cubemap on environment/cubemap slot of texture set, unless `dynamic_cubemap` is `false` in matching CM meta json.
1. [Mesh] Sets environment map scale to `1.0`, unless `environment_map_scale` is defined in CM meta json, in which case it uses that value.
1. [Mesh] Sets specular strength to `1.0`, unless `specular_strength` is defined in CM meta json, in which case it uses that value.
1. [Mesh] Sets specular color to white (`1.0`,`1.0`,`1.0`) if complex material texture contains metalness (blue channel). If `specular_color` exists in CM meta json, those values are used instead.
1. [Mesh] If CM meta json contains `glossiness` field, that value is set to the `glossiness` shader property. Otherwise it is unchanged.
1. [Mesh] Clears `parallax`, `mult-layer parallax`, or `unused01` (pbr) shader flags if set
1. [Mesh] Sets `environment mapping` shader flag
1. [Mesh] Sets `specular` shader flag if complex material texture contains glossiness (green channel). If `specular_enabled` is defined in CM meta json, that is used instead.

### TruePBR (CS Only)

When enabled, if matching PBR json patching definitions are found, meshes will be patched for TruePBR. Contrary to the other shader patchers, for something to be patched for PBR it **REQURIES** a mod-author provided JSON definition due to the added complexity of PBR. Check out the [TruePBR wiki](https://github.com/doodlum/skyrim-community-shaders/wiki/True-PBR) for more information.

# Shader Transforms

Transform patchers are able to, where possible, transform a base shader type to a better variant.

### Upgrade Parallax to Complex Material

This patcher will upgrade any base parallax material to complex material, where the resultant generated complex material map has black RGB and its alpha is the source parallax map. This will look identical in-game, but may be slightly more performance intensive due to the larger texture in VRAM. The resolution of the output map will be identical to the source parallax map. It is highly recommended to leave this enabled unless the performance difference is unacceptable to you. Complex material is just a better shader with far less issues and works with way more things (including single-pass snow! So if you run BDS 3 this is pretty much a requirement as base parallax does not work with single pass snow).

# Post-Patchers

Post patchers are run on meshes after shader patchers have set the material for the shape.

### Disable Pre-Patched Materials

This patcher will unpatch prepatched meshes where needed. Essentially the same functionality as auto parallax, but offline, and it works for both parallax and complex material, not just parallax.

## Fix Vanilla Subsurface Scattering

In a lot of cases, especially on foliage, the subsurface map used is identical to the diffuse map. This results in too dark foliage at times. This patcher will generate a de-lighted version of the diffuse and use it as the subsurface map where applicable instead. It will therefore only apply to texture sets where the diffuse and subsurface map are identical. This will result in increased VRAM as an extra texture will be loaded.

### Add Hair Flow Map (CS Only)

Community shaders has an upcoming hair shader feature which makes use of flow maps. This patcher will apply the flow map in the texture set and enable relevant flags when one exists based off the normal map.

# Global Patchers

Global patchers apply on the mesh as a whole rather than an individual shape, which the other patchers above do.

### Fix Effect Lighting (CS Only)

This patcher enables effects to receive ambient lighting (things like waterfalls and mountain fog, etc.). The technique is the same as the one used in [CS Particle Patch](https://www.nexusmods.com/skyrimspecialedition/mods/147270), however, that mod would still be useful as the mod author makes some changes by-hand which an automated tool would not be able to replicate.