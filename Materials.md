# Materials

The BMD exporter reads the **Textures list** (and each material's BMD texture slots), not the image textures connected inside the material node tree. Material nodes are a preview only, so changing or animating them cannot move TEX1 indices or swap exported textures.

* Material tab -> *J3D (BMD) Material*: **Render Mode** (Auto keeps imported values; Opaque / Cutout / Translucent), Alpha Reference, **Use Vertex Color** (preview only for now — export still derives vertex colours from the mesh layer / imported TEV data), Backface Culling. The **Textures** box lists the material's texture slots and lets you change, add or remove textures from the model's BMD texture list.
* **Create BMD Material** (Material Animation box) builds the preview nodes for a custom material using the importer's layout. The button opens a menu with the render variants: *Opaque* (alpha not connected), *Cutout* (alpha through "Greater Than", Alpha Reference / 255, 0.5 by default) and *Translucent* (alpha connected directly, *Blended*). The action has its own undo step.
* **Material Animation** box: **Add Track** allows adding material animation tracks (currently BTP *Texture Index*).
* The first texture slot is treated as the main texture and connected to Base Color; additional slots (highlights, eye masks, effect textures) are kept as separate image nodes.
* Alpha test and blending are detected from the material's `alphaComp` / `blend` data and wired into the shader (alpha test via "Greater Than", blending as *Blended*).
* GX wraps per axis (Clamp / Repeat / Mirror). If the two axes differ, the importer builds a Separate XYZ -> Math -> Combine XYZ chain in front of the image node.
* **Textures** (3D View sidebar -> *J3D*) is the shared texture list of the model. It shows every texture in export order with its index and BMD name. Materials keep their textures when the list is re-ordered. To assign a texture to a material, use the **Textures** box in *J3D (BMD) Material*. Clearing the image with the **X** button removes it from the material nodes but keeps the slot link, so assigning a new image to the same slot restores the material texture. The selected texture's GX format, mip levels, external flag and sampling (wrap, filters, LOD) are shown below the preview. Deleting a slot shifts every later TEX1 index, so if the game addresses textures by index (texture animations), keep the original slots and replace their images instead.
* New materials (without `bmd_material`) become simple unlit "texture x vertex colour" materials.
* UV layers are named `UV0`..`UV7`, vertex colours `Col0` / `Col1`.

[Home](Home)