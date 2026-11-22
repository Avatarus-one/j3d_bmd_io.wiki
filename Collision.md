# Collision (.kcl)

Stage collision (`room.kcl`, used together with `room.plc`) is imported and exported as well: *File > Import/Export > TP Collision (.kcl)*. The game derives **Link's shadow, standing height, walls and slopes from the collision mesh, not from `model.bmd`**, so a changed visual mesh needs a matching collision mesh.

* Import it with **Convert Units** enabled so both line up in Blender.
* Every collision attribute is a material called `KCL_<n>`, where `n` is the row of `room.plc`. The material of a face *is* its attribute: paint faces with another `KCL_<n>` material to change how they behave. Faces without such a material get the export option *Default Attribute*.
* Export the collision mesh only (*Selected Only*) with the **Convert Units** setting. The file contains the triangles, normals and the octree the game uses for every query.
* `room.plc` is **not** rewritten; keep the original file next to the new `room.kcl`. Attribute numbers beyond the number of rows in the PLC are reported as a warning.
* Limits: about 12000 triangles per file (the game asserts a 16-bit prism index), and the triangle winding defines the face normal, so make sure floors face upwards.

[Home](Home)
