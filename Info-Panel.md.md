# Info Panel

The **Info Panel** in Mektools is your quick-access hub for updates, support resources, and troubleshooting. Below is an overview of each button and its purpose.

---

## :heart: Support & Links 
**Clicking this button takes you to:**  
[**mektools.carrd.co**](https://mektools.carrd.co)  
where you’ll find:
- Latest download links for Mektools  
- Options to support us financially  
- Additional resources and social links  

**Preferred Sharing Link**  
If you’d like to share Mektools with others, please use our **carrd.co** link. It ensures people see the most up-to-date info and download options.

---

## :question: Wiki
**Purpose:**  
- Opens the **GitHub Wiki** for Mektools  
- Contains detailed info for every button and feature  
- Includes developer notes and troubleshooting guides  

This is your go-to for step-by-step instructions and behind-the-scenes insights.

---

## :bookmark: Issues
**Purpose:**  
- Takes you to the **GitHub Issues** page  
- Lets you report bugs, request features, or ask for help  
- Keeps everything organized for faster support  

> **Developer Note:**  
> We strongly prefer GitHub Issues over direct messages. It helps us track and resolve problems more efficiently.

---

## :arrows_counterclockwise: Update Check
**Purpose:**  
- Manually checks if there’s a newer version of Mektools on your current Git branch  
- If a new version is found, a **Download** button will appear  

> **Developer Note:**  
> Your **current version** and **branch** are stored in `manifest.json`. Mektools compares it to the online manifest in the same branch to decide if an update is available.

---

## :arrow_down: Download Button (Appears When an Update Is Available)
**What Happens When You Click It:**  
1. **Downloads** the updated source from the matching GitHub branch  
2. **Unzips** the `mektools` folder into your Blender add-ons directory  
3. Reveals a **Restart** button to finalize your update

> **Developer Note:**  
> We only move the `mektools` folder after unzipping. Other files from the repository aren’t copied over.

---

## :arrows_counterclockwise: Restart Button
**Purpose:**  
- **Launches a new Blender instance**  
- **Closes** your old instance  
- Ensures the newly updated Mektools version is fully loaded

> **Developer Note:**  
> This isn’t a true “in-place restart.” We essentially open a new Blender process, then exit the old one.

---

## Summary
- **Info Panel** centralizes all essential links, version checks, and update management  
- **Support & Links** keeps you connected to our landing page  
- **Wiki** and **Issues** direct you to comprehensive documentation and efficient support channels  
- **Update/Download** & **Restart** streamline the upgrade process  

For more details on other panels and features, check out our [Home](https://github.com/MekuMaki/Mektools/wiki) page or open an issue if you need assistance.

**Thank you for using Mektools!**

