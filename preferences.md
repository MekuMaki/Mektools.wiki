# Mektools Preferences

Mektools provides a **customizable** interface where you can enable only the features you need.  
By default, many features are **hidden** to reduce clutter and improve usability.

You can access the **Add-on Preferences** in Blender under:  
**Edit → Preferences → Add-ons → Mektools**

---

## General Settings

| **Setting** | **Description** |
|------------|----------------|
| **Check for Updates on Startup** | Automatically checks for updates **once**, 3 seconds after Blender starts. Fetches only the `manifest.json` from GitHub. If this causes issues, disable it. **(Default: On)** [More info](./info-panel). |
| **Pose Mode Toggle** | Adds a quick toggle button to switch between **Object Mode** and **Pose Mode**. Useful for Blender beginners. **(Default: Off)** |
| **Transform Tools** | Adds commonly used transform tools to the **Pose Helper** panel. Helps newer Blender users. **(Default: Off)** |

---

## Paths

The **Paths Tab** lets you configure **default paths** for import/export functions.  
If these paths are set, Mektools will **open them automatically** when using file browsers.  
Otherwise, Blender will open the **last used file location**.

| **Setting** | **Description** |
|------------|----------------|
| **Meddle GLTF Import Path** | Default folder for **Meddle GLTF imports**. |
| **TexTools FBX Import Path** | Default folder for **TexTools FBX imports**. |
| **Pose Import Path** | Default folder for **importing pose files**. |
| **Pose Export Path** | Default folder for **exporting pose files**. |

> **Note:** These settings persist after updates but **do not persist after a manual uninstall**.

---

## Experimental Features

These features are **still in development** and **may not work as expected**.  
Use them **at your own discretion** and feel free to provide feedback.

| **Setting** | **Description** |
|------------|----------------|
| **Import Spline Tail** | Adds an **experimental option** in [Meddle Import](./meddle-import) to generate a **Spline-IK** for tails. |
| **Import Pose** | Adds an **import pose button** to the [Pose Helper](./pose-helper) panel. |
| **Actors** | Adds the [Actors Panel](./Actor-Panel), allowing you to manage different armatures more easily. |

---

## Legacy Buttons

These are **deprecated** features that Mektools **no longer actively supports**.  
However, if you **still need them**, you can enable them here.

| **Setting** | **Description** |
|------------|----------------|
| **Import Shaders** | Adds the **Import Shaders** button to the [Import Panel](./import-panel). |
| **Apply Shaders** | Adds the **Apply Shaders** button to the [Import Panel](./import-panel). |
| **Fix Backface Culling** | Adds the **Fix Backface Culling** button to the [Import Panel](./import-panel). |
| **Clear Custom Split Normals** | Adds the **Clear Custom Split Normals** button to the [Import Panel](./import-panel). |
| **Clear Parents** | Adds the **Clear Parents** button to the [Import Panel](./import-panel). |
| **Import Rigs** | Adds the **Import Rigs** button to the [Import Panel](./import-panel). |

---

## Summary

- Mektools **hides** unnecessary features by default to keep the interface clean.  
- You can **enable only the tools you need** in the **Add-on Preferences**.  
- **Experimental features** may be unstable but provide **early access to upcoming tools**.  
- **Legacy buttons** bring back older features but are **no longer officially supported**.  

For further information on specific tools, check out the **Wiki pages linked above**.

**Thank you for using Mektools!**
