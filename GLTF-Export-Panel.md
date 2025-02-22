# GLTF Export Panel

The **GLTF Export Panel** allows you to export animations and models as `.glb` files,  
preconfigured for easy import into **VFX editors**.

---

## Animation Export

| **Feature** | **Description** |
|------------|----------------|
| **Animation Export** | Opens a dropdown menu of available **Actions** in Blender. Select an action and export it as a `.glb` file, optimized for use in VFX editors. |

### Export Settings
The animation export uses **Blender’s standard GLTF export** with these predefined settings:
```python 
export_format='GLB' 
use_selection=True 
export_yup=True 
export_apply=True 
export_animations=True 
export_frame_range=True 
export_anim_slide_to_zero=True 
export_animation_mode='ACTIVE_ACTIONS' 
export_optimize_animation_size=False 
export_optimize_animation_keep_anim_armature=True 
export_optimize_animation_keep_anim_object=True 
export_materials='NONE'
```


> **Developer Note:**  
> - If you experience issues with these settings or believe they should be adjusted, **please open an issue ticket** on GitHub.

---

## VFX Model Export

| **Feature** | **Description** |
|------------|----------------|
| **VFX Model Export** | Exports the selected object as a `.glb` file, using predefined settings for **VFX editing compatibility**. |

### Export Settings
The VFX model export follows these settings:

```python 
export_format='GLB' 
use_selection=True 
export_texcoords=True 
export_normals=True 
export_tangents=True 
export_yup=True 
export_apply=True 
export_materials='NONE'
```


> **Note:**  
> - This export **does NOT automatically apply a triangulate modifier**.  
> - It is **recommended** to manually apply a **Triangulate Modifier** before exporting.

> **Developer Note:**  
> - If you experience issues with these settings or believe they should be adjusted, **please open an issue ticket** on GitHub.

---

## Summary

- The **GLTF Export Panel** provides optimized `.glb` exports for **VFX editors**.  
- **Animation Export** allows exporting **Blender Actions** with preset settings.  
- **VFX Model Export** ensures **geometry compatibility** but requires **manual triangulation** before exporting.  
- If needed, export settings can be **adjusted via issue tickets**.

For further details, visit the [Preferences](./preferences) page or report any issues on **GitHub**.

**Thank you for using Mektools!**

