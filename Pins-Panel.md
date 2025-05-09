# Pins Panel   
#### Last Edit: 05.09.25 6:00 PM GMT + 1

The **Pins Panel** is an **experimental** feature in Mektools designed to help you organize, access, and manage important objects in your Blender scene — not just armatures, but **any** object. It's a refactored and extended version of the original *Actor List*, offering more flexibility and control. The feature is still evolving and may change in future updates.

!! Due to some issues we have implemented a full removal option of all operators involvved in this feature. You can find them under the addon preferences. Please restart blender after enabling/disabling it.

![image](https://github.com/user-attachments/assets/ba1c964f-af88-478b-a806-fd6bc7605f41)

---

## Panel Overview

| **Feature**             | **Description**                                                                                                                                           |
|-------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Panel Activation¹**   | Enable this panel under **Mektools Add-on Preferences → Experimental Tab**. Once enabled, a new "Pins" tab appears in the Mektools UI.                   |
| **Add/Remove Pins**     | Add or remove any object in your scene to/from the Pins list. Works with any object type — not limited to just armatures.                                |
| **Pin Selection**       | Selecting a pinned object attempts to preserve your current mode (e.g., Edit Mode or Pose Mode). Falls back to Object Mode if the previous mode isn't valid. |
| **Hide Pin**            | Hides the selected pin **and all its children**. This is different from simply pressing `H` — it's meant for hierarchical hiding, not just individual objects. |
| **Hide Armature Only**  | Lets you hide/unhide only the armature associated with a pin, independently from its meshes or other children.                                            |
| **Duplicate Pin**       | Duplicates the pinned object **along with all its children**, with an optional toggle to duplicate the entire collection it belongs to.                   |
| **Delete Pin**          | Deletes the pinned object and all of its children from the scene.                                                                                         |

---

## Developer Notes

> **1. Panel Activation**  
> This feature is **off by default**. You must enable it in the Add-on Preferences under the "Experimental" section.


> **3. Context Switching**  
> Selecting a pinned object attempts to preserve your working mode (e.g., Pose Mode, Edit Mode). If that mode isn’t valid for the selected object, it defaults to Object Mode.

---

## In Development

The **Pins** feature is still under active development. Current and upcoming plans include:

- Full support for managing **any object type**, not just armatures  
- **Context-aware switching** when selecting pins  
- **Hierarchical actions** like duplicating or deleting children automatically  
- More fine-grained **visibility controls** for different object components  
- Support for **collection-aware** operations  

---

## Notes & Warnings

- You can pin or unpin objects at any time — there's no restriction.
- Pin deletion is **destructive**: it removes the object and its children.
- If you encounter **performance issues**, consider reverting to a previous version and report the issue on GitHub.
- This feature is **experimental**. Use with caution in production scenes.
