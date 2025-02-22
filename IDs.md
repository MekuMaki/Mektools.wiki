# Mektools Operator & Panel IDs (Compact)

This page lists all **panel** and **operator** IDs in the Mektools codebase.  
Check these IDs first to avoid collisions when adding new features.

---

## Panels

| **bl_idname** | **Description** |
|--------------|----------------|
| [`mektools.pt_actors`](https://github.com/MekuMaki/Mektools/tree/main/mektools/panels/actors_pt.py) | Experimental panel showing available armatures in the scene. |
| [`VIEW3D_PT_GLBExport`](https://github.com/MekuMaki/Mektools/tree/main/mektools/panels/glb_export_panel.py) | GLTF export panel for animations and models. |
| [`VIEW3D_PT_support_community`](https://github.com/MekuMaki/Mektools/tree/main/mektools/panels/info_panel.py) | “Info” panel for update checks, support links, and general info. |
| [`VIEW3D_PT_import_panel`](https://github.com/MekuMaki/Mektools/tree/main/mektools/panels/mektools_import_panel.py) | Import panel for FBX, GLTF, rig data, etc. |
| [`MEKTOOLS_PT_MaleRigs`](https://github.com/MekuMaki/Mektools/tree/main/mektools/panels/mektools_import_panel.py) | Sub-panel for importing male “Mekrigs.” |
| [`MEKTOOLS_PT_FemaleRigs`](https://github.com/MekuMaki/Mektools/tree/main/mektools/panels/mektools_import_panel.py) | Sub-panel for importing female “Mekrigs.” |
| [`VIEW3D_PT_PoseHelper`](https://github.com/MekuMaki/Mektools/tree/main/mektools/panels/pose_panel.py) | “Pose” panel for loading, saving, and resetting poses. |

---

## Operators

| **bl_idname** | **Description** |
|--------------|----------------|
| [`mektools.ot_refresh_actors`](https://github.com/MekuMaki/Mektools/tree/main/mektools/operators/actors_ot.py) | Refreshes the Actors panel with current scene armatures. |
| [`mektools.ot_delete_actor`](https://github.com/MekuMaki/Mektools/tree/main/mektools/operators/actors_ot.py) | Deletes the chosen actor (armature) and updates the Actors list. |
| [`mektools.append_shaders`](https://github.com/MekuMaki/Mektools/tree/main/mektools/operators/append_shaders.py) | Appends materials from `shaders.blend` into the current Blender session. |
| [`mektools.restart_blender`](https://github.com/MekuMaki/Mektools/tree/main/mektools/operators/info_panel.py) | Restarts Blender by launching a new process and closing the current one. |
| [`mektools.install_update`](https://github.com/MekuMaki/Mektools/tree/main/mektools/operators/info_panel.py) | Downloads and installs the latest Mektools update. |
| [`mektools.update_check`](https://github.com/MekuMaki/Mektools/tree/main/mektools/operators/info_panel.py) | Manually checks for new releases on your current Git branch. |
| [`object.fix_backface_culling`](https://github.com/MekuMaki/Mektools/tree/main/mektools/operators/fixer_operators.py) | Disables backface culling for all materials. |
| [`mesh.clear_custom_split_normals`](https://github.com/MekuMaki/Mektools/tree/main/mektools/operators/fixer_operators.py) | Clears custom split normals on selected mesh objects. |
| [`mektools.clear_parents`](https://github.com/MekuMaki/Mektools/tree/main/mektools/operators/fixer_operators.py) | Removes parent relationships but keeps transforms for selected objects. |
| [`mektools.import_meddle_gltf`](https://github.com/MekuMaki/Mektools/tree/main/mektools/operators/import_meddle_gltf.py) | Imports a Meddle-based GLTF, merges materials, applies rig/shaders if desired. |
| [`pose.import`](https://github.com/MekuMaki/Mektools/tree/main/mektools/operators/import_pose.py) | Loads a `.pose` file onto the active armature. |
| [`pose.load_bone`](https://github.com/MekuMaki/Mektools/tree/main/mektools/operators/import_pose.py) | Internal operator for per-bone transformations when importing poses. |
| [`pose.export`](https://github.com/MekuMaki/Mektools/tree/main/mektools/operators/export_pose.py) | Exports the current armature’s pose to a `.pose` file. |
| [`export_action.glb`](https://github.com/MekuMaki/Mektools/tree/main/mektools/operators/export_glb.py) | Selects an animation and exports it as `.glb`. |
| [`export_vfxobj.glb`](https://github.com/MekuMaki/Mektools/tree/main/mektools/operators/export_glb.py) | Exports selected objects as `.glb`, optimized for VFX or simpler geometry. |

---

## Notes
- Some calls (e.g., `bpy.ops.meddle.*`) are part of **external** add-ons.
- `mektools.pt_actors` (Actors panel) is **experimental**.
- If you add new classes, ensure their `bl_idname` is unique.

**Thanks for contributing to Mektools!**  
Please open an issue on [GitHub](https://github.com/MekuMaki/Mektools/issues) if you spot any missing or duplicate IDs.
