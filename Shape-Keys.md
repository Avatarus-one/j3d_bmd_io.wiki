# Shape Keys (.bls)

## Import
1. Import the BMD first.
2. Select the target mesh, then `File > Import > J3D Shape Keys (.bls)` or `J3D Shape Keys from Folder (.bls)`.
3. In the dialog choose the target mesh, review the keys and press OK.

Keys are imported as BLS position deltas relative to the BLS base key, rotated from J3D Y-up to Blender Z-up and added to the target mesh's Basis coordinates.

BLS files contain a key named `<cluster>__orig` with zero displacement. Its BLK track holds the remainder of the normalized weights (so it can be negative) and does not move any vertex. The importer skips the first zero-displacement key of each file and imports every other key. The BLS exporter recreates an `orig` shape key automatically.

The dialog marks keys as `OK`, `Duplicate`, `Conflict`, `Base` or `Incompatible`. Duplicate/conflict detection compares the actual vertex displacement, not file names or slot counts. A key that references a vertex outside the target mesh is `Incompatible` and cannot be imported.

## Export
1. Select the mesh that contains the shape keys.
2. `File > Export > J3D Shape Keys (.bls)`.
3. Select the keys and press **Export**.

The exporter writes one BLS cluster containing the selected keys, an automatically created zero-delta original key `orig`, and a trailing base key, including generated base/key normals and the normal blend table. Normal destinations use the `bmd_normal_index` / `bmd_normal_meta` metadata written by the BMD importer/exporter. If the mesh topology or vertex positions changed, re-export the BMD first; the dialog warns when the metadata is stale.

## Requirements and limits

* BLS vertex indices must match the target mesh topology.
* The matching BMD must be exported with **Float32** positions if edited; the `s16` position option is not compatible with BLS. Normal deformation additionally requires **Float32** normals.
* **Apply Modifiers** preserves the normal metadata only when the evaluated mesh has identical topology and vertex positions. Apply topology- or position-changing modifiers before creating or exporting shape keys.
* The BLS normal pool is limited to 8192 distinct vectors by the 13-bit index field. Very large multi-key clusters may be exported with slightly reduced normal precision; positions and normal destinations are not affected.
* The export dialog validates the file before writing. Position-pool overflow, vertex-index or cluster-size overflow, normal-blend overflow, an oversized name table, non-Shift-JIS names, a missing key and base-name conflicts are listed below the key tree; resolve them before pressing **Export**.
* BLS normals do not participate in Blender shape-key creation: Blender stores vertex coordinates and recalculates normals from the geometry.
* An original BLS is only guaranteed to work with the original BMD it was made for. If the BMD is modified or re-exported, re-export the BLS as well.
* A modified BLS can still target the original BMD when the mesh was imported with this add-on.

[Home](Home)
