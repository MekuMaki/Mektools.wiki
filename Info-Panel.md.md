# Info Panel

The **Info Panel** in Mektools serves as a quick-access hub for version updates, support links, and troubleshooting resources. Here’s an overview of each element in the panel:

---

## Support & Links

- **Description:**  
  Clicking **Support & Links** takes you to our [landing page](https://mektools.carrd.co).  
- **What’s on the landing page?**  
  - The latest version download link for Mektools  
  - Ways to support the developers financially  
  - Other resources related to Mektools  
- **Preferred Sharing Link:**  
  If you want to share Mektools with others, we’d appreciate using the landing page URL so new users can easily find all relevant information.

---

## Wiki Button

- **Description:**  
  The **Wiki** button sends you directly to our GitHub Wiki.  
- **Purpose:**  
  - Access detailed documentation for each button and feature in Mektools  
  - View developer comments and troubleshooting steps  
  - Learn about ongoing or planned features

---

## Issues Button

- **Description:**  
  The **Issues** button takes you to our GitHub Issues page.  
- **Purpose:**  
  - Report bugs, request features, or ask for clarification  
  - Helps us stay organized and track issues more efficiently than direct messaging  
  - We highly recommend using Issues on GitHub if you experience any problems

---

## Update Icon

- **Description:**  
  The button with the circular arrow (update icon) manually checks for a new version of Mektools on your current Git branch.  
- **How It Works:**  
  - If you’re on the **main branch** version, it verifies whether a newer release is available.  
  - If a new update is found, a **Download** button will appear for you to install the latest version.  
- **Developer Note (manifest.json):**  
  - Your **current version** and **branch** are stored in `manifest.json`.  
  - Mektools compares your local manifest against the online manifest in the same Git branch.

---

## Download Button (When Update is Available)

- **Description:**  
  Appears if the update check finds a newer version.  
- **Function:**  
  1. **Download New Version** – Fetches the updated source from the corresponding GitHub branch.  
  2. **Unzip & Install** – Automatically extracts only the `mektools` folder from the ZIP and places it into your Blender Add-ons directory.  
  3. **Restart Prompt** – After installation, the button changes to **Restart** so you can finalize the update.

---

## Restart Button

- **Description:**  
  Replaces the **Download** button after a successful update, prompting you to relaunch Blender.  
- **How It Works:**  
  - **Opens a new Blender instance** and **closes** the current one.  
  - This ensures the newly installed version of Mektools is fully loaded.  
- **Developer Note:**  
  - This isn’t a true “restart” of the same process. It launches a **new** Blender process, then closes the old one.  

---

## Summary

- The **Info Panel** helps you keep your Mektools installation up to date, access support resources, and track issues efficiently.  
- Whenever you encounter a problem or have feedback, please open an issue on GitHub. This keeps everything organized and lets us respond more quickly.

---

**Thank you for using Mektools!**  
_If you have further questions about the Info Panel, feel free to open an issue or consult the [Home](./Home.md) page for additional resources._
