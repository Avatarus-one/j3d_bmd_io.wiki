# Known Limitations

* The material preview emulates the TEV stages (textures, raster and vertex color channels, registers, swap tables, indirect lookup, alpha test and blending), but scene lighting and fog, dithering and draw-order effects are approximations; the exporter writes the MAT3 data, not the shader editor tree.
* BMD export rejects meshes with more than 65535 unique positions, normals or UV coordinates (split the mesh first) and empty mesh selections.
* Shapes are written as triangle lists (no strips), so files are larger than the originals. MDL3 (BDL display lists) is not written.

[Home](Home)