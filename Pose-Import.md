# Pose Import

Pose Import is an **experimental feature** as it is currently **not fully accurate** when transferring poses to **Mekrig**.  
It also **lacks support for Vanilla Pose Import**, as it was primarily built as a **prototype** for transferring pose data to Mekrig.  
This process is complex due to the **amount of constraints** involved in Mekrig.

You can enable **Pose Import** via the **Add-on Preferences → Experimental Tab**.  
You can set the **Pose Import Default Filepath** in the **Paths Tab** of the **Add-on Preferences**.

---

## Pose Import Process (Backend)

### **1. Read Pose Data**
- Reads the `.pose` file from the selected filepath.

### **2. Store Visibility State of Bone Collections**
- Saves the **current state** of the armature’s **bone collections**.

> **Developer Note:**  
> - Blender **sometimes excludes hidden bones** from operations, even when targeting all bones.  
> - To prevent missing bones, **all bone collections are temporarily enabled**.

### **3. Enable All Bone Collections**
- Activates all bone collections before applying the pose.

### **4. Disable All Constraints**
- **Temporarily disables** all constraints on all bones.

> **Developer Note:**  
> - This ensures that **no constraints interfere** when applying the pose.  
> - Mekrig’s bones are **heavily constrained**, so applying a pose **without disabling constraints** would result in **incorrect transformations**.

### **5. Apply Pose to Each Bone**
- Applies each bone transform from the `.pose` file using **n_throw** as the root matrix.

> **Developer Note:**  
> - `n_throw` is used as a **base reference** since it is an **unused bone** in the rig.  
> - Attempting to use **Blender’s scene origin** as the root matrix **was explored but abandoned** after **three days of troubleshooting and suffering**.

### **6. Reverse Constraints**
- Searches for constraints and **applies them in reverse** on their corresponding target bones.
- Only affects the following constraint types:
  - **Copy Location**
  - **Copy Rotation**
  - **Copy Transform**

> **Developer Note:**  
> - This **adjusts handler bones** to where they should be, as if the pose was **manually applied in Blender with Mekrig**.  
> - **Issue:** This method struggles with **bones that have multiple targets**, such as **mouth control bones**.  
> - This is a **work in progress** issue.

### **7. Set Pole Targets**
- Moves **all pole targets** into their correct positions.

> **Developer Note:**  
> - Various **mathematical functions** were tested to calculate pole target positions dynamically, but results were always **slightly incorrect**.  
> - Currently, pole targets are **simply moved to the head of the middle IK bones**.

### **8. Re-enable Constraints**
- Restores all constraints on bones.

> **Developer Note:**  
> - This is where **most issues occur**.  
> - If any bones were not positioned correctly, they may **drift** due to constraint influence.

### **9. Reset Transform of Constraint Bones**
- Resets the transform **only for vanilla bones** that have:
  - **Copy Rotation**
  - **Copy Scale**
  - **Copy Transform** constraints.

> **Developer Note:**  
> - If **all** constrained bones were reset here, **Mekrig bones would be affected as well**, which is **not desirable**.  
> - This function specifically targets **only Vanilla bones**.
> - Currently we use outdated bone collections for this. This will be fixed in the future once we have proper dynamic popularization of bone groups for this

### **10. Reset Root Bone Rotation**
- Resets the rotation of the **root bone**.

> **Developer Note:**  
> - **Reason for this step is undocumented but important**.  
> - It was added due to **unexpected pose application behavior**.

### **11. Restore Bone Collection Visibility**
- Restores the bone collection visibility settings that were saved in **Step 2**.

