# Meddle Import

The **Meddle Import** panel allows you to import character models exported with the Meddle FFXIV plugin.  
This feature is deeply integrated into Meddle, and some settings rely on Blender’s default GLTF importer.

> **About Pose preservation:**  
> - since 1.7.3 selecting "Vanilla" on import will preserve the pose of the model. 
> - using "Mekrig" as the armature option will reset the pose before Mekrig migration

---

## GLTF Import Settings

| **Setting** | **Description** | **Default** |
|------------|----------------|------------|
| **Pack Images** | Stores all imported images inside your Blend file. This can also be done manually via *File → External Data → Pack Resources.* | ✅ On |
| **Merge Vertices** | Attempts to merge duplicate vertices where possible. **Does not merge** verts with different normals. | ❌ Off |
| **Create Collection** | Creates a new collection where the imported GLTF is stored. | ❌ Off |

> **Developer Note:**  
> - These settings are passed directly to Blender’s GLTF importer.  
> - If they are broken, it is likely a **Blender issue, not Mektools**.

---

## Mesh Options

| **Setting** | **Description** | **Default** |
|------------|----------------|------------|
| **Merge Skin** | Merges imported objects containing “skin” in their name to prevent **Subsurface Scattering (SSS) issues.** **(Default: On)** | ✅ On |
| **Merge by Material** | Merges imported objects based on shared materials. FFXIV models have many separate parts; this setting simplifies selection. **(Default: On)** | ✅ On |

---

## Shader Options

| **Setting** | **Description** | **Default** |
|------------|----------------|------------|
| **Append Meddle Shaders** | Attempts to fetch and apply shaders from your Meddle export folder to ensure the correct look in Blender. | ✅ On |

> **Developer Note:**  
> - This function is **handled by Meddle itself**.  
> - If shaders do not import correctly, the issue is likely with **Meddle, not Mektools**.

---

## Armature Settings

| **Setting** | **Description** | **Default** |
|------------|----------------|------------|
| **Disable Bone Shapes** | Disables Blender’s default GLTF bone shapes (which are icospheres by default). | ✅ On |
| **Armature Type** | Select between **Vanilla** (default FFXIV rig) or **Mekrig** (Mektools custom rig with additional features). | ✅ Mekrig |

### Mekrig Process

If **Mekrig** is selected instead of Vanilla, the following happens:
1. The imported rig is **unparented** from all meshes.
2. The correct Mekrig is **imported** based on the race ID (from iris object metadata).
3. Mekrig and the imported rig are **merged**.
4. Duplicate bones are **removed**, lost bones are **reparented**.
5. All meshes are **reparented** to Mekrig.
6. The final rig is **organized into a Mekrig Armature Collection**.

> **Developer Note:**  
> - This process **may change** in the future, as actor ID handling and race detection evolve.  

#### Additional Mekrig Settings  
*(Only available if "Mekrig" is selected)*  

| **Setting** | **Description** | **Default** |
|------------|----------------|------------|
| **Unparent Pole Targets** | Unparents elbow/knee pole targets from the hands/feet. | ❌ Off |
| **Generate Spline Tail** | Experimental feature for **Spline-IK tail control**, enabled in [Add-on Preferences](./preferences).| ❌ Off |

> **Developer Note:**  
> - The **Spline Tail** feature is currently in **prototype stage** and may not function correctly.  

---

## File Browser Behavior

The Meddle Import window allows you to **select your Meddle-exported GLTF**.  
- By default, the **file browser is filtered** to show **folders and `.gltf` files only**.  
- The browser **opens to your default Meddle import directory**.  
- You can **change this path** in the [Add-on Preferences](./preferences).  

---

