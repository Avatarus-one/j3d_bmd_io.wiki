# Animations (.bck / .blk / .btp / .bpk / .brk)

## Import

Animations can be imported by pressing **Import J3D Animations** button in the **Animations** panel. The file browser accepts `.bck`, `.blk`, `.btp`, `.bpk` and `.brk` and opens an import dialog:

* The list shows the animation type, its length and the status;
* **BCK: Allow fewer joints** allows import of BCK animations that animate fewer joints than the targeted BMD model; the remaining joints stay at rest.
* `Already imported` is evaluated per target. Such files can be checked again to re-import them; only that file's BCK, BLK, BTP, BPK or BRK track is replaced, while the other formats in the same clip are kept;
* The **BLS File** field is shown only when a BLK file is present in the list. Tracks are named from the BLS keys; without a usable BLS they are assigned in shape key order of the mesh. Missing BLS keys are imported on confirm (duplicate and conflicting keys are skipped).
* BTP files target material names and store global TEX1 indices. A file is importable when all of its materials exist on the selected BMD model.
* BPK files also target material names and animate the MAT3 material color (RGBA). They use the same material compatibility rule as BTP.
* BRK files animate the TEV register colors (C0-C3) and konst colors (K0-K3) of their materials. They use the same material compatibility rule as BTP/BPK.

## Export

Press **Export J3D Animations** button in the **Animations** panel. `File > Export > J3D Animations (.bck/.blk/.btp/.bpk/.brk)` opens the same dialog.

* **Create .arc hierarchy**: when enabled, BCK files go to `bck`, BLK files to `blk`, BTP files to `btp`, BPK files to `bpk` and BRK files to `brk` subfolders, which are created automatically.
* The list shows every mesh of the scene with its animations.
* **Shape Keys** list is shown when the selected mesh has BLK data in it's exported animation. Shape key selection is shared by all animations of the mesh; hidden `orig` track is recalculated automatically.

### Sampling

Exported animations are sampled over the range in the animation list (**Start** / **End**), converted back to joint-local scale / rotation / translation, and fitted with cubic Hermite curves using as few keys as the tolerances allow (rotation 2e-4 rad, translation 0.01 units, scale 1e-4). The exported duration is recalculated from animation range; BTP, BPK and BRK clips are re-timed to start at frame 0 because those formats have no start offset. Looped BCK/BLK clips get their closing key one frame past the range, recreated from the first frame. BRK keeps its own closing key unchanged. The evaluated pose is sampled, so constraints, IK and drivers are baked. LOOP (repeat) clips use cyclic tangents across the loop seam.

## Animation list

The **Animations** section in the J3D sidebar lists the clips of the active mesh/armature. BCK, BLK, BTP, BPK and BRK files with the same base name are combined into one clip only when their duration and loop mode also match. Selecting a clip applies its range and assigns its armature, shape-key and material actions, so new keyframes are written to the selected clip. Switching to another mesh/armature also applies that target's active clip range. Duplicating an imported mesh with its armature retargets the clip list to the new objects and gives it independent action copies.

## BCK

Imported BMDs use their original joint, so bones added or removed later do not make the model incompatible; a custom armature uses its current bone count. An animation with more joints than the model is rejected. Each animation creates a new action. The BCK curves are fitted with sparse Bezier keys. 
* BCK tracks are mapped to bones by `bmd_index`. Duplicated bones (which copy the index) are detected: the original bone keeps the track, the duplicate is left at rest and reported. Stale or missing indices are reported instead of silently animating the wrong bone.
* Any skeleton edit is safe for the next BCK export: new, duplicated and reparented bones get fresh indices and parent links, and `bmd_bone_names`/`bmd_local`/`bmd_rest` are refreshed. Stored shape-node joint indices are remapped as well. Parents always precede their children, so the exported joint order is valid for BMD and BCK files.
* Joints with a non-uniform rest scale are handled: the stored joint-local transform is used for unchanged bones, so the animation is not scaled twice. In Maya mode a joint that does not inherit its parent's scale gets `Inherit Scale: None` on its bone. Negative joint scales are preserved.
* A Blender pose bone cannot store the shear produced by rotating a non-uniformly scaled joint. Such channels are approximated (the importer/exporter reports a warning); unchanged bones and uniform scales are exact.

## Material animations

* BTP entries are matched to materials by name (automatic .001 suffix is stripped both on import and export); a file can be imported only when all of its materials exist on the target model.
* Every BTP entry stores the material texture slot (`texNo`) it drives, so one material can animate several textures through several entries. The importer creates one **Texture Index** track per slot.
* BTP animation swaps the image of the material's `tex<N>` Image Texture node. The **Texture Index** dropdown shows the texture used at the current frame; the **Slot** dropdown next to it is the material texture slot (`texNo`).
* **Add Track** lists the available material animation types. **Texture Index** opens the material texture slots; picking one adds a BTP track for that slot. **Material Color** adds a BPK track. **TEV Colors** opens the register/konst list (`C0`-`C3`, `K0`-`K3`); picking one adds a track for that color.

[Home](Home)
