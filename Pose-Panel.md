# Pose Panel

The **Pose Panel** is where you can find everything related to posing characters.  
This panel only appears when an **armature is selected**.

---

## Pose File Functions

| **Feature** | **Description** |
|------------|----------------|
| **Pose Import** | **Experimental feature**, must be enabled in [Preferences](./preferences). Allows importing a `.pose` file. [More info](./pose-import). |
| **Pose Export** | Exports the current pose of the selected armature. [More info](./pose-export). |

---

## Controls  

> **Note:** These controls are **only available** when enabled in the [General Preferences](./preferences).

| **Feature** | **Description** |
|------------|----------------|
| **Select** | Standard Blender **Box Select** function. Calls Blender’s built-in function (normally found in the T-panel). |
| **Move** | Standard Blender **Move Transform** function. Calls Blender’s built-in function (normally found in the T-panel). |
| **Rotate** | Standard Blender **Rotate Transform** function. Calls Blender’s built-in function (normally found in the T-panel). |
| **Scale** | Standard Blender **Scale Transform** function. Calls Blender’s built-in function (normally found in the T-panel). |
| **Orientation** | Dropdown to switch between Blender’s **built-in transform orientations** (normally found in the top menu of the 3D viewport). |
| **Object Mode / Pose Mode Switch** | Toggle switch to swap between **Object Mode** and **Pose Mode**. **Must be enabled in Preferences**. |

---

## Reset Bones

> **Note:** These buttons only appear when in **Pose Mode**.

| **Feature** | **Description** |
|------------|----------------|
| **Pose Reset** | Resets **all** bones in the armature to their default transform (position, rotation, and scale). Ignores selected bones. |
| **Selection Reset** | Resets **only the selected bones** to their default transform (position, rotation, and scale). |

---

## Summary

- The **Pose Panel** is only visible when an armature is selected.  
- **Pose Import & Export** provide `.pose` file support (Import must be enabled in Preferences).  
- **Transform controls** are **optional** and must be enabled in Preferences.  
- **Reset functions** help quickly reset poses for selected bones or the entire armature.  

For further details, visit the [Preferences](./preferences) page or check the dedicated guides for [Pose Import](./pose-import) and [Pose Export](./pose-export).

**Thank you for using Mektools!**
