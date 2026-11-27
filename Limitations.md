# Known Limitations

* The material nodes emulate the TEV stages (textures, raster, registers, alpha test and blending), but not the game's scene lighting, fog, dithering or draw-order effects; the exporter always writes the stored MAT3 data, not the node tree.
* BMD export rejects meshes with more than 65535 unique positions, normals or UV coordinates (split the mesh first) and empty mesh selections.
* Shapes are written as triangle lists (no strips), so files are larger than the originals. MDL3 (BDL display lists) is not written.

[Home](Home)