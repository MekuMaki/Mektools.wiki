# Mektools Operator & Panel IDs (Compact)

This page lists all **panel** and **operator** IDs in the Mektools codebase.  
Check these IDs first to avoid collisions when adding new features.

---

## Panels

| **bl_idname** |
|--------------|
| [`mektools.pt_actors`](https://github.com/MekuMaki/Mektools/tree/main/mektools/panels/actors_pt.py) |
| [`VIEW3D_PT_GLBExport`](https://github.com/MekuMaki/Mektools/tree/main/mektools/panels/glb_export_panel.py) |
| [`VIEW3D_PT_support_community`](https://github.com/MekuMaki/Mektools/tree/main/mektools/panels/info_panel.py) |
| [`VIEW3D_PT_import_panel`](https://github.com/MekuMaki/Mektools/tree/main/mektools/panels/mektools_import_panel.py) |
| [`MEKTOOLS_PT_MaleRigs`](https://github.com/MekuMaki/Mektools/tree/main/mektools/panels/mektools_import_panel.py) |
| [`MEKTOOLS_PT_FemaleRigs`](https://github.com/MekuMaki/Mektools/tree/main/mektools/panels/mektools_import_panel.py) |
| [`VIEW3D_PT_PoseHelper`](https://github.com/MekuMaki/Mektools/tree/main/mektools/panels/pose_panel.py) |

---

## Operators

| **bl_idname** |
|--------------|
| [`mektools.ot_refresh_actors`](https://github.com/MekuMaki/Mektools/tree/main/mektools/operators/actors_ot.py) |
| [`mektools.ot_delete_actor`](https://github.com/MekuMaki/Mektools/tree/main/mektools/operators/actors_ot.py) |
| [`mektools.append_shaders`](https://github.com/MekuMaki/Mektools/tree/main/mektools/operators/append_shaders.py) |
| [`mektools.restart_blender`](https://github.com/MekuMaki/Mektools/tree/main/mektools/operators/info_panel.py) |
| [`mektools.install_update`](https://github.com/MekuMaki/Mektools/tree/main/mektools/operators/info_panel.py) |
| [`mektools.update_check`](https://github.com/MekuMaki/Mektools/tree/main/mektools/operators/info_panel.py) |
| [`object.fix_backface_culling`](https://github.com/MekuMaki/Mektools/tree/main/mektools/operators/fixer_operators.py) |
| [`mesh.clear_custom_split_normals`](https://github.com/MekuMaki/Mektools/tree/main/mektools/operators/fixer_operators.py) |
| [`mektools.clear_parents`](https://github.com/MekuMaki/Mektools/tree/main/mektools/operators/fixer_operators.py) |
| [`mektools.import_meddle_gltf`](https://github.com/MekuMaki/Mektools/tree/main/mektools/operators/import_meddle_gltf.py) |
| [`pose.import`](https://github.com/MekuMaki/Mektools/tree/main/mektools/operators/import_pose.py) |
| [`pose.load_bone`](https://github.com/MekuMaki/Mektools/tree/main/mektools/operators/import_pose.py) |
| [`pose.export`](https://github.com/MekuMaki/Mektools/tree/main/mektools/operators/export_pose.py) |
| [`export_action.glb`](https://github.com/MekuMaki/Mektools/tree/main/mektools/operators/export_glb.py) |
| [`export_vfxobj.glb`](https://github.com/MekuMaki/Mektools/tree/main/mektools/operators/export_glb.py) |

---

## Notes
- Some calls (e.g., `bpy.ops.meddle.*`) are part of **external** add-ons.
- `mektools.pt_actors` (Actors panel) is **experimental**.
- If you add new classes, ensure their `bl_idname` is unique.

**Thanks for contributing to Mektools!**  
Please open an issue on [GitHub](https://github.com/MekuMaki/Mektools/issues) if you spot any missing or duplicate IDs.
