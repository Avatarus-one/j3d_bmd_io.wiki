# Animations (.bck / .blk / .btp / .bpk / .brk / .btk)

## Import

Animations can be imported by pressing **Import J3D Animations** button in the **Animations** panel. The file browser accepts `.bck`, `.blk`, `.btp`, `.bpk`, `.brk` and `.btk` and opens an import dialog:

* The list shows the animation type, its length and the status.
* **BCK: Allow fewer joints** allows import of BCK animations that animate fewer joints than the targeted BMD model; the remaining joints stay at rest.
* `Already imported` is evaluated per target. Such files can be checked again to re-import them; only that file's BCK, BLK, BTP, BPK, BRK or BTK track is replaced, while the other formats in the same clip are kept;
* The **BLS File** field is shown only when a BLK file is present in the list. Tracks are named from the BLS keys; without a usable BLS they are assigned in shape key order of the mesh. Missing BLS keys are imported on confirm (duplicate and conflicting keys are skipped).
* Material animation formats are matched by name. They are compatible when all of its materials exist on the selected BMD model.
* BTP files store global TEX1 indices.
* BPK files animate the MAT3 material color (RGBA).
* BRK files animate the TEV register colors (C0-C3) and konst colors (K0-K3) of their materials.
* BTK files animate a material texture matrix (center, translation, rotation and scale).

## Export

Press **Export J3D Animations** button in the **Animations** panel. `File > Export > J3D Animations (.bck/.blk/.btp/.bpk/.brk/.btk)` opens the same dialog.

* **Create .arc hierarchy**: when enabled, BCK files go to `bck`, BLK files to `blk`, BTP files to `btp`, BPK files to `bpk`, BRK files to `brk` and BTK files to `btk` subfolders, which are created automatically.
* The list shows every mesh of the scene with its animations.
* **Shape Keys** list is shown when the selected mesh has BLK data in it's exported animation. Shape key selection is shared by all animations of the mesh; hidden `orig` track is recalculated automatically.

### Sampling

Exported animations are sampled over the range in the animation list (**Start** / **End**), converted back to joint-local scale / rotation / translation, and fitted with cubic Hermite curves using as few keys as the tolerances allow (rotation 2e-4 rad, translation 0.01 units, scale 1e-4). The evaluated pose is sampled, so constraints, IK and drivers are baked. LOOP (repeat) clips use cyclic tangents across the loop seam. The exported duration is recalculated from animation range; BTP, BPK, BRK and BTK clips are re-timed to start at frame 0 because those formats have no start offset. Looped BCK/BLK clips get their closing key one frame past the range, recreated from the first frame. Material curves (BPK, BRK, BTK) are clipped to Start/End: keys outside the range are replaced by boundary keys sampled from the curve. 

## Animation list

The **Animations** section in the J3D sidebar lists the clips of the active mesh/armature. BCK, BLK, BTP, BPK, BRK and BTK files with the same base name are combined into one clip only when their duration and loop mode also match. Selecting a clip applies its range and assigns its armature, shape-key and material actions, so new keyframes are written to the selected clip. Switching to another mesh/armature also applies that target's active clip range. Duplicating an imported mesh with its armature retargets the clip list to the new objects and gives it independent action copies.

## Copy Animation

The **Copy Animation** button in the **Animations** panel copies tracks from the active clip into a new clip or existing one.

* **Source Animation** selects the clip to copy from.
* **Destination** selects a target: **New Animation**, **Same Animation** and a list of clips of the current armature.
* **Source Tracks** and **Result Tracks** show the selected and resulting track groups side by side. Tracks that already exist in the destination are disabled to avoid overwriting them.
* Each material group let's you change the target material. It lists the materials used within the current armature only.

## Retarget Animations

Use **Retarget Animations** in the **Animations** panel to transfer the active model's animation tracks to another armature.

* Select the **Target Armature** and choose the animation formats to transfer.
* Mappings are filled automatically by matching names. Manual editing is also available.
* **Rewrite existing** is off by default: formats already present on the target clip are skipped. Enable it to replace them.
* **Proportional Retargeting** adapts bone translation for armatures with different proportions. **Compensate root motion** scales root movement using the target/source rest height.
* Use **Retargeted Animations** list to choose which ones are transferred.

## BCK

Imported BMDs use their original joint, so bones added or removed later do not make the model incompatible; a custom armature uses its current bone count. An animation with more joints than the model is rejected. Each animation creates a new action. The BCK curves are fitted with sparse Bezier keys. 
* BCK tracks are mapped to bones by `bmd_index`. Duplicated bones (which copy the index) are detected: the original bone keeps the track, the duplicate is left at rest and reported. Stale or missing indices are reported instead of silently animating the wrong bone.
* Any skeleton edit is safe for the next BCK export: new, duplicated and reparented bones get fresh indices and parent links, and `bmd_bone_names`/`bmd_local`/`bmd_rest` are refreshed. Stored shape-node joint indices are remapped as well. Parents always precede their children, so the exported joint order is valid for BMD and BCK files.
* Joints with a non-uniform rest scale are handled: the stored joint-local transform is used for unchanged bones, so the animation is not scaled twice. In Maya mode a joint that does not inherit its parent's scale gets `Inherit Scale: None` on its bone. Negative joint scales are preserved.
* A Blender pose bone cannot store the shear produced by rotating a non-uniformly scaled joint. Such channels are approximated (the importer/exporter reports a warning); unchanged bones and uniform scales are exact.

## BTP

* Every BTP entry stores the material texture slot (`texNo`) it drives, so one material can animate several textures through several entries. The importer creates one **Texture Index** track per slot.
* BTP animation swaps the image of the material's `tex<N>` Image Texture node. The **Texture Index** dropdown shows the texture used at the current frame; the **Slot** dropdown next to it is the material texture slot (`texNo`).

[Home](Home)
