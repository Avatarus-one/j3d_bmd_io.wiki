# Known Limitations

* No TEV shading in Blender; the Blender materials are only a preview.
* BMD export rejects meshes with more than 65535 unique positions, normals or UV coordinates (split the mesh first) and empty mesh selections.
* Shapes are written as triangle lists (no strips), so files are larger than the originals. MDL3 (BDL display lists) is not written.

[Home](Home)