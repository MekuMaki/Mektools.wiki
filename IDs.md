# Mektools Operator & Panel IDs

This page lists all **panel** and **operator** classes in the Mektools codebase. If you’re a developer looking to extend or integrate Mektools, please check these IDs first to avoid conflicts.

---

## Panels

| **Class Name**                    | **bl_idname**                  | **Source File**              | **Description**                                                                                         |
|-----------------------------------|--------------------------------|------------------------------|---------------------------------------------------------------------------------------------------------|
| **MEKTOOLS_PT_Actors**           | `mektools.pt_actors`           | actors_pt.py                 | Experimental “Actors” panel that shows a list of armatures in the scene.                                |
| **VIEW3D_PT_GLBExport**          | `VIEW3D_PT_GLBExport`          | glb_export_panel.py          | GLTF Export panel for exporting animations and models.                                                  |
| **VIEW3D_PT_support_community**  | `VIEW3D_PT_support_community`  | info_panel.py                | “Info” panel for update checks, support links, and general information.                                 |
| **VIEW3D_PT_ImportPanel**        | `VIEW3D_PT_import_panel`       | mektools_import_panel.py     | Import panel for FBX, GLTF, rigs, or other specialized import tasks.                                    |
| **MEKTOOLS_PT_MaleRigs**         | `MEKTOOLS_PT_MaleRigs`         | mektools_import_panel.py     | Sub-panel for importing male “Mekrigs.”                                                                 |
| **MEKTOOLS_PT_FemaleRigs**       | `MEKTOOLS_PT_FemaleRigs`       | mektools_import_panel.py     | Sub-panel for importing female “Mekrigs.”                                                               |
| **VIEW3D_PT_PoseHelper**         | `VIEW3D_PT_PoseHelper`         | pose_panel.py                | “Pose” panel for handling pose files, transforms, and reset functions.                                  |

---

## Operators

| **Class Name**                                 | **bl_idname**                               | **Source File**            | **Description**                                                                                                   |
|------------------------------------------------|---------------------------------------------|----------------------------|-------------------------------------------------------------------------------------------------------------------|
| **MEKTOOLS_OT_ACTORS_RefreshActors**           | `mektools.ot_refresh_actors`                | actors_ot.py               | Refreshes the Actors panel with up-to-date armatures in the scene.                                               |
| **MEKTOOLS_OT_ACTORS_DeleteActor**             | `mektools.ot_delete_actor`                  | actors_ot.py               | Removes the selected actor (armature) and updates the Actors list.                                                |
| **MEKTOOLS_OT_AppendShaders**                  | `mektools.append_shaders`                   | append_shaders.py          | Appends materials from a shaders.blend file into the current Blender session.                                    |
| **MEKTOOLS_OT_RestartBlender**                 | `mektools.restart_blender`                  | info_panel.py              | Restarts Blender by launching a new instance and closing the current one.                                        |
| **MEKTOOLS_OT_InstallUpdate**                  | `mektools.install_update`                   | info_panel.py              | Downloads and installs the latest Mektools update.                                                                |
| **MEKTOOLS_OT_CheckForUpdate**                 | `mektools.update_check`                     | info_panel.py              | Manually checks for a new Mektools version on your current Git branch.                                           |
| **OBJECT_OT_fix_backface_culling**             | `object.fix_backface_culling`               | fixer_operators.py         | Disables backface culling for all materials in the Blend file.                                                   |
| **MESH_OT_clear_custom_split_normals**         | `mesh.clear_custom_split_normals`           | fixer_operators.py         | Clears custom split normals for the selected mesh objects.                                                       |
| **MEKTOOLS_OT_ClearParents**                   | `mektools.clear_parents`                    | fixer_operators.py         | Clears parent relationships (while keeping transforms) for selected objects.                                     |
| **MEKTOOLS_OT_ImportGLTFFromMeddle**           | `mektools.import_meddle_gltf`               | import_meddle_gltf.py      | Imports a GLTF file from Meddle, merges objects/materials, and optionally applies rig or shader operations.      |
| **IMPORT_POSE_OT**                             | `pose.import`                               | import_pose.py             | Imports a .pose file to the active armature, applying transformations to matching bones.                         |
| **POSE_OT_LoadBone**                           | `pose.load_bone`                            | import_pose.py             | Internal operator (called by `pose.import`) that loads a single bone’s transform from the .pose file.            |
| **MEKTOOLS_OT_ImportFBXFromTexTools**          | `mektools.import_textools_fbx`              | import_textools_fbx.py     | Imports an FBX from TexTools, performs cleanup, merges with Mekrig, and reassigns armature references.           |
| **AutoMatFixOperator**                         | `material.material_fixer_auto`              | lizzer_auto_shaders.py     | Automatically applies appended shaders to selected objects, matching their names to the right node group.        |
| **MEKTOOLS_OT_ImportMekrigMidlanderMale**      | `mektools.import_mekrig_midlander_male`     | mekrig_operators.py        | Appends the “Midlander Male” rig from Mekrig assets.                                                             |
| **MEKTOOLS_OT_ImportMekrigHighlanderMale**     | `mektools.import_mekrig_highlander_male`    | mekrig_operators.py        | Appends the “Highlander Male” rig.                                                                               |
| **MEKTOOLS_OT_ImportMekrigElezenMale**         | `mektools.import_mekrig_elezen_male`        | mekrig_operators.py        | Appends the “Elezen Male” rig.                                                                                   |
| **MEKTOOLS_OT_ImportMekrigMiqoteMale**         | `mektools.import_mekrig_miqote_male`        | mekrig_operators.py        | Appends the “Miqote Male” rig.                                                                                   |
| **MEKTOOLS_OT_ImportMekrigRoegadynMale**       | `mektools.import_mekrig_roegadyn_male`      | mekrig_operators.py        | Appends the “Roegadyn Male” rig.                                                                                 |
| **MEKTOOLS_OT_ImportMekrigAuraMale**           | `mektools.import_mekrig_aura_male`          | mekrig_operators.py        | Appends the “Aura Male” rig.                                                                                     |
| **MEKTOOLS_OT_ImportMekrigHrothgarMale**       | `mektools.import_mekrig_hrothgar_male`      | mekrig_operators.py        | Appends the “Hrothgar Male” rig.                                                                                 |
| **MEKTOOLS_OT_ImportMekrigVieraMale**          | `mektools.import_mekrig_viera_male`         | mekrig_operators.py        | Appends the “Viera Male” rig.                                                                                    |
| **MEKTOOLS_OT_ImportMekrigLalafellBoth**       | `mektools.import_mekrig_lalafell_both`      | mekrig_operators.py        | Appends the “Lalafell” rig (used for both male and female).                                                      |
| **MEKTOOLS_OT_ImportMekrigMidlanderFemale**    | `mektools.import_mekrig_midlander_female`   | mekrig_operators.py        | Appends the “Midlander Female” rig.                                                                              |
| **MEKTOOLS_OT_ImportMekrigHighlanderFemale**   | `mektools.import_mekrig_highlander_female`  | mekrig_operators.py        | Appends the “Highlander Female” rig.                                                                             |
| **MEKTOOLS_OT_ImportMekrigElezenFemale**       | `mektools.import_mekrig_elezen_female`      | mekrig_operators.py        | Appends the “Elezen Female” rig.                                                                                 |
| **MEKTOOLS_OT_ImportMekrigMiqoteFemale**       | `mektools.import_mekrig_miqote_female`      | mekrig_operators.py        | Appends the “Miqote Female” rig.                                                                                 |
| **MEKTOOLS_OT_ImportMekrigRoegadynFemale**     | `mektools.import_mekrig_roegadyn_female`    | mekrig_operators.py        | Appends the “Roegadyn Female” rig.                                                                               |
| **MEKTOOLS_OT_ImportMekrigAuraFemale**         | `mektools.import_mekrig_aura_female`        | mekrig_operators.py        | Appends the “Aura Female” rig.                                                                                   |
| **MEKTOOLS_OT_ImportMekrigHrothgarFemale**     | `mektools.import_mekrig_hrothgar_female`    | mekrig_operators.py        | Appends the “Hrothgar Female” rig.                                                                               |
| **MEKTOOLS_OT_ImportMekrigVieraFemale**        | `mektools.import_mekrig_viera_female`       | mekrig_operators.py        | Appends the “Viera Female” rig.                                                                                  |
| **POSE_RESET_OT**                              | `pose.reset`                                | pose_helper.py             | Resets the transform (location, rotation, scale) of **every** bone in the active armature.                       |
| **POSE_RESET_OT_Selection**                    | `pose.reset_selection`                      | pose_helper.py             | Resets the transform of **selected** bones in Pose Mode.                                                         |
| **EXPORT_POSE_OT**                             | `pose.export`                               | export_pose.py             | Exports the current armature’s pose (selected bones/groups) to a `.pose` file.                                   |
| **EXPORT_ACTION_OT_glb**                       | `export_action.glb`                         | export_glb.py             | Prompts you to select an Action, then exports that animation as a `.glb` file with custom settings.              |
| **EXPORT_VFXOBJ_OT_glb**                       | `export_vfxobj.glb`                         | export_glb.py             | Exports the selected objects as a `.glb` file, optimized for VFX or simpler geometry.                            |

---

## Additional References

- Some operator calls (e.g., `bpy.ops.meddle.*`, `bpy.ops.pose.*`) refer to **external** add-ons or modules not fully shown here.  
- The “Actors” feature (panel `mektools.pt_actors`) is **experimental** and may change or expand over time.  
- Some utility calls (like `bpy.ops.mektools.append_shaders`) may exist in other scripts within the Mektools project.

---

## Usage & Conventions

- **Panels** typically appear in Blender’s *3D View → Sidebar (N-panel)* under the “Mektools” category.
- **Operators** follow Blender’s naming convention: `addonname.action_description`. For example, `mektools.clear_parents`.
- If you’re adding new operators or panels, make sure their `bl_idname` doesn’t collide with any existing IDs.

---

**Thank you for helping keep Mektools organized!**  
If you spot any missing or duplicate IDs, please open an issue on the [GitHub repo](https://github.com/MekuMaki/MekTools). 
