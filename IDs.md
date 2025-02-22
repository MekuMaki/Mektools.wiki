# Mektools Operator & Panel IDs (Compact)

This page lists all **panel** and **operator** classes in the Mektools codebase.  
Check these IDs first to avoid collisions when adding new features.

---

## Panels

| **Class (bl_idname)**              | **File**                   | **Description**                                                                                 |
|------------------------------------|----------------------------|-------------------------------------------------------------------------------------------------|
| MEKTOOLS_PT_Actors (mektools.pt_actors)         | actors_pt.py              | Experimental panel that shows available armatures in the scene.                                |
| VIEW3D_PT_GLBExport (VIEW3D_PT_GLBExport)       | glb_export_panel.py       | GLTF export panel for animations and models.                                                    |
| VIEW3D_PT_support_community (VIEW3D_PT_support_community) | info_panel.py             | “Info” panel for update checks, support links, and general info.                                |
| VIEW3D_PT_ImportPanel (VIEW3D_PT_import_panel)  | mektools_import_panel.py  | Import panel for FBX, GLTF, rig data, etc.                                                      |
| MEKTOOLS_PT_MaleRigs (MEKTOOLS_PT_MaleRigs)      | mektools_import_panel.py  | Sub-panel for importing male “Mekrigs.”                                                         |
| MEKTOOLS_PT_FemaleRigs (MEKTOOLS_PT_FemaleRigs)  | mektools_import_panel.py  | Sub-panel for importing female “Mekrigs.”                                                       |
| VIEW3D_PT_PoseHelper (VIEW3D_PT_PoseHelper)      | pose_panel.py             | “Pose” panel for loading, saving, and resetting poses.                                          |

---

## Operators

| **Class (bl_idname)**                            | **File**                    | **Description**                                                                                  |
|--------------------------------------------------|-----------------------------|--------------------------------------------------------------------------------------------------|
| MEKTOOLS_OT_ACTORS_RefreshActors (mektools.ot_refresh_actors) | actors_ot.py               | Refreshes the Actors panel with current scene armatures.                                         |
| MEKTOOLS_OT_ACTORS_DeleteActor (mektools.ot_delete_actor)     | actors_ot.py               | Deletes the chosen actor (armature) and updates the Actors list.                                 |
| MEKTOOLS_OT_AppendShaders (mektools.append_shaders)           | append_shaders.py          | Appends materials from `shaders.blend` into your current Blender session.                        |
| MEKTOOLS_OT_RestartBlender (mektools.restart_blender)         | info_panel.py              | Restarts Blender by launching a new process and closing the current one.                         |
| MEKTOOLS_OT_InstallUpdate (mektools.install_update)           | info_panel.py              | Downloads and installs the latest Mektools update.                                               |
| MEKTOOLS_OT_CheckForUpdate (mektools.update_check)            | info_panel.py              | Manually checks for new releases on your current Git branch.                                     |
| OBJECT_OT_fix_backface_culling (object.fix_backface_culling)  | fixer_operators.py         | Disables backface culling for all materials.                                                     |
| MESH_OT_clear_custom_split_normals (mesh.clear_custom_split_normals) | fixer_operators.py | Clears custom split normals on selected mesh objects.                                            |
| MEKTOOLS_OT_ClearParents (mektools.clear_parents)             | fixer_operators.py         | Removes parent relationships but keeps transforms for selected objects.                          |
| MEKTOOLS_OT_ImportGLTFFromMeddle (mektools.import_meddle_gltf)| import_meddle_gltf.py      | Imports a Meddle-based GLTF, merges materials, applies rig/shaders if desired.                   |
| IMPORT_POSE_OT (pose.import)                                    | import_pose.py             | Loads a `.pose` file onto the active armature.                                                   |
| POSE_OT_LoadBone (pose.load_bone)                               | import_pose.py             | Internal operator for per-bone transformations when importing poses.                             |
| MEKTOOLS_OT_ImportFBXFromTexTools (mektools.import_textools_fbx)| import_textools_fbx.py     | Imports a TexTools FBX, cleans up, merges with Mekrig, and reassigns armature references.        |
| AutoMatFixOperator (material.material_fixer_auto)              | lizzer_auto_shaders.py     | Automates shader assignment on selected objects, matching their names to correct node groups.    |
| MEKTOOLS_OT_ImportMekrig… (various)                             | mekrig_operators.py        | Operators to append specific male/female “Mekrig” rigs (Midlander, Elezen, etc.).                |
| POSE_RESET_OT (pose.reset)                                      | pose_helper.py             | Resets location/rotation/scale of **all** bones in the active armature.                          |
| POSE_RESET_OT_Selection (pose.reset_selection)                  | pose_helper.py             | Resets transforms of **selected** bones only.                                                    |
| EXPORT_POSE_OT (pose.export)                                    | export_pose.py             | Exports the current armature’s pose to a `.pose` file.                                           |
| EXPORT_ACTION_OT_glb (export_action.glb)                        | export_glb.py              | Select an action to export as `.glb` with custom settings.                                        |
| EXPORT_VFXOBJ_OT_glb (export_vfxobj.glb)                        | export_glb.py              | Exports selected objects as `.glb`, optimized for simpler geometry or VFX usage.                  |

---

## Notes
- Some calls (e.g., `bpy.ops.meddle.*`) are part of **external** add-ons.
- `mektools.pt_actors` (Actors panel) is **experimental**.
- If you add new classes, ensure their `bl_idname` is unique.

**Thanks for contributing to Mektools!**  
Please open an issue on [GitHub](https://github.com/MekuMaki/MekTools/issues) if you spot any missing or duplicate IDs.
