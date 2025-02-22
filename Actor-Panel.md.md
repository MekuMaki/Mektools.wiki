# Actor Panel

The **Actor Panel** is an **experimental** feature in Mektools that provides an easier way to manage and switch between armatures (actors) in your Blender scene. It’s currently in development and may change or expand in future updates.

---

## Panel Overview

| **Feature**            | **Description**                                                                                                                                     |
|------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| **Panel Activation¹**  | Enable this panel under **Mektools Add-on Preferences → Experimental Tab**. Once activated, a new "Actor" tab appears in the Mektools interface.     |
| **Refresh Button²**    | Updates the **Actor List** by detecting available armatures in the current scene. This refresh happens automatically when you import a new character. |
| **Actor List³**        | Displays the detected armatures. Selecting one here retains your current mode (e.g., Pose Mode), so there’s no need to jump back to Object Mode.      |

---

## Developer Notes

> **1. Panel Activation**  
> This feature is **off by default**. You must toggle it on in the Add-on Preferences’ “Experimental” section.  
> *(We’ll add a dedicated page for Add-on Preferences soon.)*

> **2. Refresh Button**  
> Internally calls `bpy.ops.mektools.ot_refresh_actors()` to repopulate the actor list. This also triggers automatically when a character is imported.

> **3. Actor List**  
> Currently only selects armatures from the list. **Manually selecting** an armature in the scene **will not** change the highlighted actor in the Actor Panel.

---

## In Development

This feature is **actively evolving**. Planned capabilities include:
- **Simple Actor Renaming** without altering the underlying armature name  
- **Duplicating Actors** (and associated meshes/collections)  
- **Deleting Actors** to remove armature, meshes, and leftover collections  
- **Swapping Meshes** on an existing actor with new character imports  
- **Rig Updates**, such as switching to newer or different rig setups (e.g., different FFXIV races)

---

## Summary

- The **Actor Panel** consolidates armature (actor) management, aiming for faster scene navigation.  
- It’s an **opt-in experimental** feature, so be prepared for changes as it’s refined.  
- If you run into any issues or have suggestions, please [open an issue](./Issues.md).  

For more information on Mektools’ other panels and features, visit the [Home](./Home.md) page or check the rest of this Wiki.

**Thank you for using Mektools!**
