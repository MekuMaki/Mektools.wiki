# Mektools Operator & Panel IDs (Compact)

This page lists all **panel** and **operator** classes in the Mektools codebase.  
Check these IDs first to avoid collisions when adding new features.

---

## Panels

| **Class (bl_idname)**              | **File**                   | **Description**                                                                                 |
|------------------------------------|----------------------------|-------------------------------------------------------------------------------------------------|
| [MEKTOOLS_PT_Actors](https://github.com/MekuMaki/Mektools/tree/main/mektools/panels/actors_pt.py) (`mektools.pt_actors`)         | actors_pt.py              | Experimental panel that shows available armatures in the scene.                                |
| [VIEW3D_PT_GLBExport](https://github.com/MekuMaki/Mektools/tree/main/mektools/panels/glb_export_panel.py) (`VIEW3D_PT_GLBExport`)       | glb_export_panel.py       | GLTF export panel for animations and models.                                                    |
| [VIEW3D_PT_support_community](https://github.com/MekuMaki/Mektools/tree/main/mektools/panels/info_panel.py) (`VIEW3D_PT_support_community`) | info_panel.py             | “Info” panel for update checks, support links, and general info.                                |
| [VIEW3D_PT_ImportPanel](https://github.com/MekuMaki/Mektools/tree/main/mektools/panels/mektools_import_panel.py) (`VIEW3D_PT_import_panel`)  | mektools_import_panel.py  | Import panel for FBX, GLTF, rig data, etc.                                                      |
| [MEKTOOLS_PT_MaleRigs](https://github.com/MekuMaki/Mektools/tree/main/mektools/panels/mektools_import_panel.py) (`MEKTOOLS_PT_MaleRigs`)      | mektools_import_panel.py  | Sub-panel for importing male “Mekrigs.”                                                         |
| [MEKTOOLS_PT_FemaleRigs](https://github.com/MekuMaki/Mektools/tree/main/mektools/panels/mektools_import_panel.py) (`MEKTOOLS_PT_FemaleRigs`)  | mektools_import_panel.py  | Sub-panel for importing female “Mekrigs.”                                                       |
| [VIEW3D_PT_PoseHelper](https://github.com/MekuMaki/Mektools/tree/main/mektools/panels/pose_panel.py) (`VIEW3D_PT_PoseHelper`)      | pose_panel.py             | “Pose” panel for loading, saving, and resetting poses.                                          |

---

## Operators

| **Class (bl_idname)**                            | **File**                    | **Description**                                                                                  |
|--------------------------------------------------|-----------------------------|--------------------------------------------------------------------------------------------------|
| [MEKTOOLS_OT_ACTORS_RefreshActors](https://github.com/MekuMaki/Mektools/tree/main/mektools/operators/actors_ot.py) (`mektools.ot_refresh_actors`) | actors_ot.py               | Refreshes the Actors panel with current scene armatures.                                         |
| [MEKTOOLS_OT_ACTORS_DeleteActor](https://github.com/MekuMaki/Mektools/tree/main/mektools/operators/actors_ot.py) (`mektools.ot_delete_actor`)     | actors_ot.py               | Deletes the chosen actor (armature) and updates the Actors list.                                 |
| [MEKTOOLS_OT_AppendShaders](https://github.com/MekuMaki/Mektools/tree/main/mektools/operators/append_shaders.py) (`mektools.append_shaders`)           | append_shaders.py          | Appends materials from `shaders.blend` into your current Blender session.                        |
| [MEKTOOLS_OT_RestartBlender](https://github.com/MekuMaki/Mektools/tree/main/mektools/operators/info_panel.py) (`mektools.restart_blender`)         | info_panel.py              | Restarts Blender by launching a new process and closing the current one.                         |
| [MEKTOOLS_OT_InstallUpdate](https://github.com/MekuMaki/Mektools/tree/main/mektools/operators/info_panel.py) (`mektools.install_update`)           | info_panel.py              | Downloads and installs the latest Mektools update.                                               |
| [MEKTOOLS_OT_CheckForUpdate](https://github.com/MekuMaki/Mektools/tree/main/mektools/operators/info_panel.py) (`mektools.update_check`)            | info_panel.py              | Manually checks for new releases on your current Git branch.                                     |
| [OBJECT_OT_fix_backface_culling](https://github.com/MekuMaki/Mektools/tree/main/mektools/operators/fixer_operators.py) (`object.fix_backface_culling`)  | fixer_operators.py         | Disables backface culling for all materials.                                                     |
| [MESH_OT_clear_custom_split_normals](https://github.com/MekuMaki/Mektools/tree/main/mektools/operators/fixer_operators.py) (`mesh.clear_custom_split_normals`) | fixer_operators.py | Clears custom split normals on selected mesh objects.                                            |
| [MEKTOOLS_OT_ClearParents](https://github.com/MekuMaki/Mektools/tree/main/mektools/operators/fixer_operators.py) (`mektools.clear_parents`)             | fixer_operators.py         | Removes parent relationships but keeps transforms for selected objects.                          |
| [MEKTOOLS_OT_ImportGLTFFromMeddle](https://github.com/MekuMaki/Mektools/tree/main/mektools/operators/import_meddle_gltf.py) (`mektools.import_meddle_gltf`)| import_meddle_gltf.py      | Imports a Meddle-based GLTF, merges materials, applies rig/shaders if desired.                   |
| [IMPORT_POSE_OT](https://github.com/MekuMaki/Mektools/tree/main/mektools/operators/import_pose.py) (`pose.import`)                                    | import_pose.py             | Loads a `.pose` file onto the active armature.                                                   |
| [POSE_OT_LoadBone](https://github.com/MekuMaki/Mektools/tree/main/mektools/operators/import_pose.py) (`pose.load_bone`)                               | import_pose.py             | Internal operator for per-bone transformations when importing poses.                             |
| [EXPORT_POSE_OT](https://github.com/MekuMaki/Mektools/tree/main/mektools/operators/export_pose.py) (`pose.export`)                                    | export_pose.py             | Exports the current armature’s pose to a `.pose` file.                                           |
| [EXPORT_ACTION_OT_glb](https://github.com/MekuMaki/Mektools/tree/main/mektools/operators/export_glb.py) (`export_action.glb`)                        | export_glb.py              | Select an action to export as `.glb` with custom settings.                                        |
| [EXPORT_VFXOBJ_OT_glb](https://github.com/MekuMaki/Mektools/tree/main/mektools/operators/export_glb.py) (`export_vfxobj.glb`)                        | export_glb.py              | Exports selected objects as `.glb`, optimized for VFX or simpler geometry.                        |

---

## Notes
- Some calls (e.g., `bpy.ops.meddle.*`) are part of **external** add-ons.
- `mektools.pt_actors` (Actors panel) is **experimental**.
- If you add new classes, ensure their `bl_idname` is unique.

**Thanks for contributing to Mektools!**  
Please open an issue on [GitHub](https://github.com/MekuMaki/Mektools/issues) if you spot any missing or duplicate IDs.

