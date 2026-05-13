The files in this repo contain a skeleton that's compatible with Blender 4.5 (for dae/collada) and 5+ that can be used for rigging without any addons.

**Note:** The bones are set up slightly differently in `.glb` vs `.dae`! You should use the `.glb` version unless you have a strong reason to choose `.dae`. Use the version that matches the filetype you're going to export. Since Collada (.dae) is no longer supported in Blender 5, and Second Life is transitioning to glTF, using dae files is not recommended.

The dae file includes leaf bones (eg. `mSkull_end`) as a workaround for accuracy of the Second Life viewer importer. These need to be removed from the vertex groups of the model being imported, otherwise you'll get `"unrecognized joint name"` errors and the model will import without any weights.

Due to the necessary leaf bones, the dae file doesn't include wings, tail, or hind legs, but it includes bento face and fingers.

**Note:** These files should be usable for animating too, but Second Life only supports BVH and its own Anim files for animations. Exported BVH files will work, but they will be converted to Anim during import to Second Life. Animations also have a very low file size requirement, so animations will lose some accuracy during import, especially with BVH. Blender addons like Avastar can export Anim files.

These files have been provided by Gaia Clary (Avastar) [on the official Second Life Discord server](https://discord.com/channels/677442248157167619/968504343911346196/1503812634104037406).

For older versions of Blender, you could also check out the [Plywood Cube addon for Blender](https://github.com/felixwolf/plywood-cube), which can generate the rig from scratch.
