# Textures

* The importer stores the original encoded texture bytes (all mips, palettes) on each image. On export, images that still match the imported pixels are written back **byte-identically**, so texture packs that match textures by content keep working. Only edited images, or images whose format / mip setting you changed, are re-encoded. 
* Palette formats are decoded on import; C4, C8 and C14X2 are re-encoded from RGBA formats with an octree quantizer (16, 256 or 16,384 colors). The quantizer is a Python 3 / RGBA port of [delimitry/octree_color_quantizer](https://github.com/delimitry/octree_color_quantizer) (MIT).
* Edited images update the GX transparency flag and the mipmap flag; I4/I8 format switches to IA4/IA8 (RGB565 switches to CMPR/RGB5A3) when the edited pixels now contain alpha.

## J3D -> Textures

The BMD exporter reads the **Textures** list in J3D side panel and BMD texture slots in **Material** tab, not the image textures connected inside the material node tree. Material nodes are a just a preview, so changing or animating them cannot move TEX1 indices, swap exported textures or affect exported material in any way.

* **Textures** is the texture list of the model. It shows every texture in export order with its index and BMD name. Materials keep their textures when the list is re-ordered. To assign a texture to a material, use the **Textures** box in *BMD Material*.
* Image-level settings are **GX Format**, **Mip Levels** and **External Texture** checkbox.
* The **Sample Settings** box holds the sampler state of that TEX1 entry (wrap, filters, LOD, bias). Two entries may share one image and clamp/repeat it differently.
* I4 / I8 and IA4 / IA8 textures are intensity masks, not color: GX samples their RGB as the raw intensity. The importer marks them **Non-Color**. That keeps the TEV value equal to the stored byte, matching the game; their alpha stays raw either way.

## Texture formats (GX)

| Format | Bits/px | Colors | Alpha | Notes |
| --- | --- | --- | --- | --- |
| **CMPR** | 4 | 4×4 blocks, two RGB565 endpoints + two mixed colors | 1-bit transparency | DXT1-like block compression; smallest files, slight banding |
| **RGB5A3** | 16 | RGB555 (32,768) or RGB444 (4,096) | 3-bit (8 levels) or fully opaque | Per-texel choice between RGB555 opaque and RGB444 + alpha |
| **RGBA32** (RGBA8) | 32 | 16.7M (8 bits per channel) | 8-bit (256 levels) | Largest format, no quality loss |
| **RGB565** | 16 | 65,536 (5/6/5 bits) | None | Good for opaque textures |
| **IA8** | 16 | 256 grayscale levels | 8-bit (256 levels) | Intensity + alpha; imported as a **Non-Color** data image |
| **IA4** | 8 | 16 grayscale levels | 4-bit (16 levels) | Intensity + alpha; imported as a **Non-Color** data image |
| **I8** | 8 | 256 grayscale levels | None (sampled A = I) | Intensity only; imported as a **Non-Color** data image |
| **I4** | 4 | 16 grayscale levels | None (sampled A = I) | Smallest uncompressed format; imported as a **Non-Color** data image |
| **C4** | 4 | 16 palette entries | From palette | Octree-quantized from RGBA |
| **C8** | 8 | 256 palette entries | From palette | Octree-quantized from RGBA |
| **C14X2** | 16 | 16,384 palette entries | From palette | Octree-quantized from RGBA; 14-bit index + 2 unused bits |

## External textures (`STG_00/texc`)

Some `Stage` models keep their texture pixels outside the BMD. In `TEX1`, such an entry has `imageOffset = 0`; the game loads the picture at runtime from the stage's `texc` folder (for example `STG_00/texc/texture.bti`). The BMD still stores the sampling settings (wrap mode, filters, LOD, size) and the material bindings.

On import the add-on searches for the textures automatically:
* `STG_00/texc`
* `STG_00/../texc`

If some textures cannot be found, the **Import Settings** dialog will open. Fix the missing textures by changing **texc Path**.

Imported external images show the real pixels and remember their source file. On export they stay **external**: the BMD gets a header-only `TEX1` entry again unless you untick **External Texture** (for example to make the room self-contained).

When several imported BMDs contain the same texture name, the importer reuses an existing image if its pixels and sampling settings are identical. Same-named textures that differ get a separate image (and Blender's `.001` suffix, which is stripped on export automatically). Imported external textures keep the original `.bti` bytes, so an unchanged texture exports exactly as it was imported.

Any image can be converted into an external texture: select it in the Image Editor and tick **External Texture** in the *J3D (BMD) Texture* panel. Use the **Export Textures** button in the sidebar *Textures* section (or *File > Export > J3D Textures (.bti)*) and check **External only** to write the external textures to a folder. Existing textures that didn't change are not overwritten. Different textures that would use the same `.bti` file name are shown as `conflict` (that may happen when you import several BMD models at once). The BTI keeps the image format, mip count, wrap/filter settings and palette data when they can be reused.

### Dusklight warning

Dusklight resolves external textures from the archive's file table. It replaces entries that already exist in an archive; it cannot add a new file entry. To add a newly externalized texture, rebuild and replace the whole .arc archive with the `.bti` included in its `texc` folder.

## Runtime textures (placeholders)

Some texture slots in stage and character models contain no image data and no matching external file: their data offset in the TEX1 header is 0 and the game fills the slot at runtime (for example texture pattern animations). The importer detects them, creates a grey placeholder image and ticks **External Texture** in the image panel. The exporter writes them back as header-only entries (data offset 0). Never untick the option for such an image unless you really want to ship a fixed texture there - otherwise the game shows the embedded picture instead of the runtime one.

# Materials

* Copying a BMD material gives the copy its own MAT3 data. Shader edits, texture changes and shader presets on one copy does not affect the other, and the copy exports under its own material name. Material animation tracks belong to the original: a copy loses its **Texture Index** fields and action assignment, while the original keeps its keys.
* Assigning a material to another model keeps its shader. If it has material animation tracks, the target model always gets a copy without those tracks, even when the **Textures** match. Meshes that share one armature are one model and may keep a single material when its textures match that armature; different models always get separate copies. If the textures don't match, the copy also gets different texture indices. Missing textures become empty slots; if they exist on another model, a dialog lets you choose which to transfer. Changing the order of **Textures** list while having a shared material will also create a copy of it to avoid reordering it for other models.
* Every BMD material has an editable **BMD TEV Stage Editor** node graph in addition to its preview material nodes. Editing material properties or TEV Stage Editor nodes keeps the MAT3 data, TEV graph and preview material in sync.

## Material tab -> *BMD Material*

* **Create BMD Material** builds a new material with 1 TEV Stage and its editable TEV graph. Use **Render Settings** to change its blend type.
* *Export Shader* writes the material's MAT3 data as a `json` preset.
* *Import Shader* reads a `json` shader file and replaces the material's current shader. Matched textures are resolved automatically; textures the model does not have are added as empty slots. Copy the material first if you need to keep a backup of its original shader.
* **Rebuild Material** regenerates the TEV Stage Editor graph and the preview node graph from the active shader data without changing the stored MAT3 values or the material's texture slots. Use it to refresh a material whose preview nodes or TEV stage graph were created by an older add-on version or when the material is broken. **Rebuild All Materials** in the **Utility** section does the same for all assigned BMD materials in the scene.
* **Render Settings** section edits the render state stored in the material's MAT3 block. Its preset menu applies a blend preset: **Opaque**, **Cutout**, **Translucent**, **Additive**, **Subtract** or **Replace**. The available sub-panels are:
  * **Blend** — blend mode, source/destination factors and logic operation.
  * **Alpha Compare** — compare toggles and reference values for both compare stages, plus the combine operation.
  * **Depth** — depth test, depth function, depth write and early depth compare.
  * **NBT Scale** — enable and scale X/Y/Z.
  * **Fog** — enable fog, fog type, center, start/end/near/far Z, color and the 10 range-adjustment values.
  * **Color Channels** — per-channel enable, material/vertex and ambient/vertex source toggles, the 8 light mask bits, diffuse function and attenuation function for Color 0, Alpha 0, Color 1 and Alpha 1.
  * **Light Colors** — enable and color for each of the 8 material lights.
  * **Misc** — **Backface** culling, **Frontface** culling and **Dither**.
* The **Textures** tab lists the material's texture slots and lets you change, add or remove textures used by this material.
* **Colors** tab edits the active shader's MAT3 colors: **Material Color** and **Ambient Color**, the TEV color registers **C0, C1, C2, Prev** and the constant colors **K0-K3**. The **Swap Tables** sub-panel lists the TEV color swap tables.
* **Matrices** tab edits the texture matrices used by the shader. A matrix can drive ordinary **UV** mapping or generated texture coordinates — **Pos**, **Normal**, **Binormal** or **Tangent** texGen.
* The **Animation** tab lists animation tracks of the material; **Add Track** lists the available material animation types. **Texture Index** opens the material texture slots (BTP). **Colors** opens the submenu with **Material Color** (BPK) and the TEV colors (BRK). **Texture Matrix** adds one BTK track for a normal matrix and **Post Texture Matrix** for a post matrix.
* Removing a track also deletes its keys from every animation of the material.

## TEV Stage Editor

Every BMD material has an editable TEV stage node graph. Choose **BMD TEV Stage Editor** in a Node Editor's tree selector, or press `F3` and run **TEV Stage Editor** while the material is active.

### Overview

* Each TEV stage is contained within a frame named `TEV Stage N`. Input nodes show their current source and expose the relevant fields; output nodes choose the destination register.
* Enable **Show Stage Connections** in the editor header or context menu to show the register links between stages.
* The graph and the *BMD Material* panel edit the same MAT3 data: changes update the preview immediately. Use **Rebuild Material** only to regenerate a broken or outdated graph.
* Native **Mute** (hotkey M) on a stage frame or branch node temporarily deactivates that branch in the preview without deleting the stored MAT3 data.

### Editing stages

* **Inputs**: click an input node's source menu to choose **Texture**/**Texture Alpha**, **Raster**/**Raster Alpha**, **C0-C2**, **Prev**, **K0-K3** or GX constants, **Zero**/**Half**/**One**. Texture inputs choose the material texture slot, the texcoord source (`UV#`, `Pos`, `Normal`, `Binormal`, `Tangent`) and the texture matrix. Raster inputs choose the GX raster channel, toggle vertex color/ambient usage and edit material/ambient colors inline.
* **Math**: the **Lerp** node switches between Lerp and Compare; **Operation** picks Add/Subtract; **Bias** picks None/`+0.5`/`-0.5`; **Scale** picks x1/x2/x4/x0.5; **Clamp** toggles color clamping.
* **Outputs**: each output node selects **Prev**, **C0**, **C1** or **C2** independently for color and alpha.

### Stage tools

* The editor header and context menu provide **Add TEV Stage**, **Copy TEV Stage Data** / **Paste TEV Stage Data**, and **Stage Order** with **Move Stage Up** / **Move Stage Down** or direct move to another stage. `Ctrl+Up` / `Ctrl+Down` in the Node Editor moves the active stage up or down.
* Stage copy/paste copies TEV stage data (inputs, math, outputs, order and indirect data) and remaps texture references when possible.
* The Node Editor **Add** menu adds helper nodes: **Texture Matrix**, **Swap Table**, **Indirect Effect**, **Indirect Map** and **Indirect Matrix**.

### Helper nodes

* **Texture Matrix**: choose an existing matrix, copy/paste/reset it, remove it, or edit its fields. Its output feeds texture inputs. Mirrors the **Matrices** tab.
* **Swap Table**: choose swap table and map output `R`/`G`/`B`/`A` to source channels; add/remove tables. Its output feeds the texture/raster swap pins. Mirrors the **Colors** tab Swap Tables.
* **Indirect Effect**: configures the per-stage indirect setup.
* **Indirect Map**: selects the map slot, the material texture sampled by the lookup, the **TexGen** (MAT3 `texCoord` entry used by the Indirect stage) and horizontal/vertical coordinate scale.
* **Indirect Matrix**: selects one of indirect matrices, its preset and scale exponent, and edits the 2x3 matrix values.

## Limitations

* **BMWR / BMWE models**: are modified at runtime, the game replaces the material's render mode with **Cutout**, Alpha Ref = 128 and adds one more texgen and TEV stage to every material for warp effect, so the material's own Blend settings selected in Blender have no effect in the game.

[Home](Home)