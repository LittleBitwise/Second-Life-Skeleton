The files in this repo contain a skeleton that's compatible with Blender 4.5 (for dae/collada) and 5+ that can be used for rigging without any addons.

# Export from Blender
To export Collada (dae): Use Blender 4.5 with the `sl+open sim rigged` preset, and you must check `Apply` under Global Orientation with `Forward Axis: -X` and `Up Axis: Z`.

To export GLTF (glb): The default export settings will work. When using "Limit to selected objects", the armature must be selected as well.

# Import to Blender
- The `dae` file can be imported using default settings.
- The `blend` file can be opened directly, or
  - `File > Append...` and import `Collection / SL Default Skeleton` from the file.
  - Appending will add the skeleton to your scene without changing your Blender layout!
  - Using the `blend` file will include colors for attachment (black) and volume (teal) bones in Edit mode.

# Notes
- Deform Bones are prefixed with "m" like `mPelvis`, `mSkull`, etc.
- Attachment Bones are prefixed with "a" like `aSkull`, `aAvatar Center`, etc.
- Volume Bones use full caps like `BUTT`, `LEFT_PEC`, etc.

Be aware that the Second Life skeleton is **not perfectly symmetric**. Particularly the original bones like the hip/collar (and all child bones) are not mirrored. It's not an error in the files, that's how it really is.

# Changelog
- 2026-12-22
	- Now has correct UV maps!
	- Added bone colors to `blend` file
	- Lower, Upper, Head, Eyes are separate objects
	- Rebuilt the skeleton from the viewer's source files
	- Removed pre-exported files; terrible re-import experience
- 2026-5-16
	Improved version based on Gaia Clary's addon
- 2026-5-13
	- Initial release!
