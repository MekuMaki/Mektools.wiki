# Pose Export

The **Pose Export** feature allows you to export the current pose of your character.  
It works for both **Mekrig** and **Vanilla armatures**.

---

## File Browser Behavior

- The export window **has no file filter**.
- The default save location is set in the **[Add-on Preferences](./preferences) → Paths Tab**.
- If no path is set, Blender will open the **last used file location**.

---

## Export Options

| **Setting** | **Description** | **Default** |
|------------|----------------|------------|
| **Include Position** | Exports the **position** (location) of bones. | ✅ On |
| **Include Rotation** | Exports the **rotation** of bones. | ✅ On |
| **Include Scale** | Exports the **scale** of bones. | ✅ On |

> **Note:**  
> - These options are available for **edge cases** where specific transforms need to be excluded.  
> - Normally, **only rotation is required** for posing, while position and scale are not often needed.

---

## Bone Group Selection

During export, you can **toggle** which **bone groups** to include in the `.pose` file.

| **Bone Group** | **Description** | **Default** |
|--------------|----------------|------------|
| **Hair** | Includes bones related to hair movement. | ✅ On |
| **Face** | Includes bones controlling facial expressions. | ✅ On |
| **Hand L** | Includes bones for the **left hand**. | ✅ On |
| **Hand R** | Includes bones for the **right hand**. | ✅ On |
| **Tail** | Includes bones controlling the character’s tail. | ✅ On |
| **Gear** | Includes bones associated with **equipped gear**. | ✅ On |
| **Body** | Includes **main body bones**, excluding the above groups. | ✅ On |

> **Note:**  
> - These groups are **currently hardcoded** in `bonegroups.json`.  
> - The list is **subject to change** as the pose system evolves.

---

## Planned Future Changes

The **current pose export system is outdated** due to limitations in handling **individual bones**.  
In future updates, the exported bone groups will be:

1. **Dynamically generated** based on **Bone Collections** instead of a static JSON file.
2. **Include IVCS bones** or **other custom bones** used in FFXIV character mods.
3. **Give GPosers more flexibility** to customize their pose exports.

