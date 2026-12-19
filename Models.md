# Models

1. **Import**

   **Convert Units**: the model is scaled to `0.01` (100 J3D units = 1 m).
   * **Bone Orientation** defines each bone's local frame. **X-forward (nicer bones)** rotates the rest frame so the bone Y follows the joint X (Maya-style). **Joint axes (exact)** keeps the J3D joint axes, so pose channels map directly to joint-local axes, but bones no longer follow Blender's Y-along-bone convention.
   * **Import Meshes** imports the armature and mesh.
   * **Import Shaders** builds an editable **BMD TEV Stage Editor** graph and full TEV preview for every material; turning it off creates simple texture previews. Such materials stay simple on BMD export unless a shader is created or imported into them.
   * **Import Shape Keys** scans the model folder and its sibling `bls` folder for the BLS that matches the imported mesh.
   * **Import Animations** imports every BCK, BTP, BPK, BRK and BTK found in the model folder and the sibling `bck` / `btp` / `bpk` / `brk` / `btk` folders, plus BLK from `blk` when the BLS shape keys were imported successfully. BCK import is skipped for static one-joint models when the only bone is named like the mesh or is `world_root`.
   * The model is imported as one mesh object whose vertices keep the original BMD `VTX1` position order (`vertex i` is source position `i`).

2. **Edit meshes / textures**

   * Append new bones rather than re-ordering existing ones; reordering is supported, but it changes joint indices (external files that address joints by index must follow).

3. **Export**

   * **Export** with the armature or mesh selected (*Selected Only*).
   * **Convert Units** defaults to the model's `bmd_scale`; when enabled the export writes J3D units back.


## BMD detection and custom meshes

Only objects that carry BMD data (or are deformed by a BMD armature) are treated as J3D models. 
* For a new mesh, select it and press **Initialize as BMD** in the **Utility** section. The operator adds the BMD metadata and armature when it has none, then collects the Image Texture nodes into the J3D **Textures** list and writes their indices into the materials' metadata. 
* For a new collision mesh, select a custom mesh and press **Initialize as KCL**.

## Attachment

The **Attachment** section in **Utility** allows parenting BMD armatures to each other and provides automatic presets for some models that require non-zero transforms.

* **Attach Armature**: choose the armature to attach the current selection to, then select a bone in the 3D View. Hold `Alt` to keep the current position and rotation instead of snapping to the bone.
* **Detach Armature** removes the constraints for selected armatures and resets them to the origin.
* **Offsets** allows editing Location and Rotation offset for attached armature manually or by selecting a preset. Select a preset first for automatic attachment to the correct bone.

## What is preserved
* Joint order, hierarchy and parameters of unchanged bones, INF1 flags (Maya mode on Uri). Animations address joints by index, so the order matters.
* Original joint and material names are kept, and manual bone renames are exported. Blender's automatic `.001` duplicate suffix is stripped on export; duplicated bones/materials keep the original name (J3D addresses them by index).
* The original vertex order is kept through a BMD -> Blender -> BMD round trip: exported positions are written in the imported order and distinct vertices that share the same coordinates are no longer merged. Export also restores the source shape nodes (one shape per original INF1 node) using a small per-face node index, including the original SHP1 matrix type (billboard).
* Normals use a canonical layout instead of being globally sorted. Every corner is addressed by its `(vertex, normal)` pair, so the normal array keeps a stable order and index.
* The importer stores the original per-corner normal indices, position order information and a topology hash on the mesh (`bmd_normal_index`, `bmd_normal_meta`). BMD export updates this metadata to the normal layout of the newly written file.
* **All** textures in their original order with wrap / filter / LOD settings, including textures no material uses (e.g. eye textures swapped by texture animations). Duplicate names are allowed.
* The complete material block (TEV stages, color channels, texture matrices, fog, blend ...) is kept as JSON in the material custom property `bmd_material`.

### Index stability (important for the game)
The game and its animations address textures, shapes and materials **by index**, so the exporter keeps them stable: shapes are written in their original shape-index order, materials in their original order, every texture of the imported model is written in its original position (even those no material uses, such as the eye frames), and shapes stay attached to their original joint. Imported materials without faces and shapes without geometry are written as placeholders instead of being dropped, so their indices do not shift. After a BMD export the armature's joint indices and rest data are refreshed automatically, so a later BCK export matches the file that was just written. Blender deletes images and materials that have no user when a file is saved, so imported images and materials get a *Fake User*. If a texture is still missing at export time, it is restored from the original BMD (the path is remembered at import, or set *Original BMD* in the export options); otherwise the export stops with an error instead of silently writing a shifted texture list that crashes the game.

## Skinning layout (DRW1 / EVP1)
The game's loader computes the number of draw matrices as `DRW1 entries - envelopes` and fills the weighted ones as `view * envelope[k]`. The exporter therefore writes DRW1 exactly like the original tools: all rigid entries first, then one weighted entry per envelope in order, then the same envelopes once more as filler. Every export is checked against these rules before it is written (`validate_engine_layout`), which parses only the DRW1/EVP1/JNT1/SHP1 chunks so large models stay fast; an export that would crash the game raises an error instead.

## Vertex formats
Positions, normals and UVs are set in the 3D View sidebar, **J3D > BMD Vertex Formats**. Each has two choices: **Float32** and **s16**.

**Positions**

| Option | Format |
| --- | --- |
| Float32 | float32 |
| s16 | signed 16-bit; fraction defaults to 6 |

If the coordinates do not fit the selected fraction, the exporter falls back to float32 for that array.

**Normals**

| Option | Format |
| --- | --- |
| Float32 | float32 |
| s16 | signed 16-bit; fraction defaults to 14 |

**UVs**

| Option | Format |
| --- | --- |
| Float32 | float32 |
| s16 | signed 16-bit; fraction defaults to 14 |

The UV choice applies to every UV set in the mesh. Colors are always written as `u8` (`RGBA8`).

The exporter still uses triangle **strips** only, stores shape bounds in model space (radius measured from the origin) and puts a bounding box on the root joint only.

[Home](Home)
