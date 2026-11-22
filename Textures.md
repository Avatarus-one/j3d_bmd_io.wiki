# Textures and HD Texture Packs

The importer stores the original encoded texture bytes (all mips, palettes) on each image. On export, images that still match the imported pixels are written back **byte-identically**, so texture packs that match textures by content keep working. Only edited images, or images whose format / mip setting you changed, are re-encoded (CMPR, RGB5A3, RGBA32, RGB565, IA8, IA4, I8, I4, C4, C8, C14X2). Palette formats are decoded on import; C4, C8 and C14X2 can also be chosen for any image and are re-encoded from RGBA with an octree quantizer (16, 256 or 16,384 colors). The quantizer is a Python 3 / RGBA port of [delimitry/octree_color_quantizer](https://github.com/delimitry/octree_color_quantizer) (MIT). Edited images update the GX transparency flag and the mipmap flag; an automatically kept format is switched to CMPR / RGB5A3 when the edited pixels now contain alpha.

## Texture formats (GX)
| Format | Bits/px | Colors | Alpha | Notes |
| --- | --- | --- | --- | --- |
| **CMPR** | 4 | 4×4 blocks, two RGB565 endpoints + two mixed colors | 1-bit transparency | DXT1-like block compression; smallest files, slight banding |
| **RGB5A3** | 16 | RGB555 (32,768) or RGB444 (4,096) | 3-bit (8 levels) or fully opaque | Per-texel choice between RGB555 opaque and RGB444 + alpha |
| **RGBA32** (RGBA8) | 32 | 16.7M (8 bits per channel) | 8-bit (256 levels) | Largest format, no quality loss |
| **RGB565** | 16 | 65,536 (5/6/5 bits) | None | Good for opaque textures |
| **IA8** | 16 | 256 grayscale levels | 8-bit (256 levels) | Intensity + alpha |
| **IA4** | 8 | 16 grayscale levels | 4-bit (16 levels) | Intensity + alpha |
| **I8** | 8 | 256 grayscale levels | None | Intensity only |
| **I4** | 4 | 16 grayscale levels | None | Smallest uncompressed format |
| **C4** | 4 | 16 palette entries | From palette | Octree-quantized from RGBA |
| **C8** | 8 | 256 palette entries | From palette | Octree-quantized from RGBA |
| **C14X2** | 16 | 16,384 palette entries | From palette | Octree-quantized from RGBA; 14-bit index + 2 unused bits |

## External stage textures (`STG_00/texc`)
Some stage models keep their texture pixels outside the BMD. In `TEX1`, such an entry has `imageOffset = 0`; the game loads the picture at runtime from the stage's `texc` folder (for example `STG_00/texc/I_Kusa_A.bti`). The BMD still stores the sampling settings (wrap mode, filters, LOD, size), the texture name and the material bindings.

On import the add-on searches for the textures automatically:
* `STG_00/texc`
* `STG_00/../texc`

If some textures are still missing, the import opens **Import Settings** first. Its **External Textures** section lists the BMD file(s) and their external textures, plus a **texc Path** field.

Imported external images show the real pixels and remember their source file (`bmd_external_path`, shown in *Image Editor -> Image -> J3D (BMD) Texture*). On export they stay **external**: the BMD gets a header-only `TEX1` entry again unless you untick **External Texture** (for example to make the room self-contained).

When several imported BMDs contain the same texture name, the importer reuses an existing image if its pixels and sampling settings are identical. Same-named textures that differ get a separate image (and Blender's `.001` suffix). Imported external textures keep the original `.bti` bytes, so an unchanged texture exports exactly as it was imported.

Any image can be converted into an external texture: select it in the Image Editor and tick **External Texture** in the *J3D (BMD) Texture* panel. Use the **Export Textures** button in the sidebar *Textures* section (or *File > Export > J3D Textures (.bti)*) to write the external textures to a folder. Textures that didn't change or cannot be written are disabled. Different textures that would use the same `.bti` file name are shown as `conflict` and are not overwritten. The exporter uses the texture name as a lowercase `.bti` file name and only overwrites files whose contents changed. The BTI keeps the image format, mip count, wrap/filter settings and palette data when they can be reused.

## Dusklight warning

Dusklight resolves external textures from the archive's file table. It replaces entries that already exist in an archive; it cannot add a new file entry. To add a newly externalized texture, rebuild and replace the whole .arc archive with the `.bti` included in its `texc` folder.

## Runtime textures (placeholders)

Some texture slots in stage and character models contain no image data and no matching external file: their data offset in the TEX1 header is 0 and the game fills the slot at runtime (for example texture pattern animations). The importer detects them, creates a grey placeholder image and ticks **External Texture** in the image panel. The exporter writes them back as header-only entries (data offset 0). Never untick the option for such an image unless you really want to ship a fixed texture there - otherwise the game shows the embedded picture instead of the runtime one (in older versions of this add-on this showed up as green/black checkerboard patterns, because header bytes were read as pixels).

[Home](Home)