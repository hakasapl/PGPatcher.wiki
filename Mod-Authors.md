This page will describe best practices for mod authors packaging their mods to work nicely with ParallaxGen.

## File Naming

**Always** use standard naming conventions for your textures. The following table shows standard conventions for different texture types:

| Texture Type | Suffix |
| ------------ | ------ |
| Diffuse      | `_d.dds` or `.dds` |
| Normal       | `_n.dds` or `_msn.dds` |
| Glow         | `_g.dds` |
| Skin Tint    | `_sk.dds` |
| Height       | `_p.dds` |
| Environment / Cubemap | `_e.dds` |
| Environment Mask / Complex Material | `_m.dds`, `_em.dds`, `_envmask.dds` |
| RMAOS | `_rmaos.dds` |
| Fuzz | `_f.dds` |
| Inner Layer | `_i.dds` |
| Subsurface Tint | `_s.dds` |
| Coat Normal Roughness | `_cnr.dds` |
| Backlight | `_b.dds`, `_bl.dds` |

## Packaging

The ParallaxGen compatible variant of your mod **should not** contain:

* Any meshes except those that are custom made for a specific texture (for geometry and UV mapping, not for shader type)
  * Including meshes that could otherwise be patched can prevent users from using the meshes they want.
* Any plugins that modify `TXST` or `MODL` records
  * PG will **NOT** patch a specific mesh if the user specifies that a non-special-shader mod (not Parallax, CM, or PBR) has higher priority than a special shader mod. This is intended to allow the user to use vanilla mods mixed with special shader mods. If the mod author includes edits to TXST records, it will be left alone and there would be a mismatch between the shader in the mesh and what the actual textures reflect. This is particularly important for PBR.
* In the case of PBR, PBR texture swap JSONs should also not be included in the main file if a corresponding patcher JSON exists.

The mod author could include an optional file on their page that includes the above items if the mod author would like to support non-ParallaxGen users as well. It is better and cleaner for the users to keep these files separate so PG users do not have to download the extra file.

*NOTE:* Landscape mode are an exception to the above since landscape isn't meshes. I don't think a user would want a different mod running their dirtcliffs than their landscapes so the above rules can be ignored for landscape mods.