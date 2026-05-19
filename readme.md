The files in this repo contain a skeleton that's compatible with Blender 4.5 (for dae/collada) and 5+ that can be used for rigging without any addons.

# Export from Blender
To export Collada (dae): Use Blender 4.5 with the `sl+open sim rigged` preset, and you must check `Apply` under Global Orientation with `Forward Axis: -X` and `Up Axis: Z`.

To export GLTF (glb): You can use default export settings. When using "Limit to selected objects", the armature must be selected as well.

# Import to Blender
- The `dae` file can be imported using default settings.
- The `glb` file should be imported with "Disable Bone Shape" checked (under Bones & Skin).
- The `blend` file contains a collection called "Second Life Skeleton" which should be imported via File > Append. The file can be used directly, but it will override your personal workspace layout/settings.

If the imported armature shows up as spheres, they can be disabled by selecting the armature and unchecking "Shapes" in Properties > Data > Viewport Display. This can be avoided by disabling bone shapes during import.

# Notes
- Deform Bones are prefixed with "m" like `mPelvis`, `mSkull`, etc.
- Attachment Bones are prefixed with "a" like `aSkull`, `aAvatar Center`, etc.
- Volume Bones use full caps like `BUTT`, `LEFT_PEC`, etc.

Be aware that the Second Life skeleton is **not perfectly symmetric**. Particularly the original bones like the hip/collar (and all child bones) are not mirrored. It's not an error in the files, that's how it really is.

P.S. Thank you to Gaia Clary for releasing the [Avatar Workbench](https://deliveries.avalab.org/products/workbench/) for free.
