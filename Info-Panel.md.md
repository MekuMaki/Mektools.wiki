# Info Panel

The **Info Panel** in Mektools is your quick-access hub for links, updates, and troubleshooting. Here’s a concise overview:

| **Button**             | **Description**                                                                                                                                                      |
|------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Support & Links**    | Links to the [Mektools Landing Page](https://mektools.carrd.co), containing the latest downloads, ways to support the devs, and other resources.                     |
| **Wiki**              | Opens the GitHub Wiki, where you’ll find detailed documentation for each feature and dev insights.                                                                   |
| **Issues**            | Takes you to the GitHub Issues page for bug reports, feature requests, or help.                                                                                      |
| **Update Check¹**      | Manually checks for a newer version on your current Git branch. If found, a **Download** button appears.                                                            |
| **Download²**          | Fetches the updated source from the matching GitHub branch, unzips only the `mektools` folder into your Blender add-ons directory, then shows a **Restart** button. |
| **Restart³**           | Opens a **new** Blender instance, then closes the current one to fully load the newly installed Mektools version.                                                   |

---

## Developer Notes

>**1**  
> This compares your local `manifest.json` (which stores current version and branch) with the online manifest on the corresponding Git branch to determine if an update is available.

**²**  
> Only the `mektools` folder is transferred after unzipping. Other files in the repository aren’t included in the update process.

**³**  
> This is not a true in-place restart. A new Blender process is opened, and the old one is shut down.

---

## Summary

- The **Info Panel** centralizes your most important Mektools actions (support, documentation, and updates).  
- If you encounter any issues, please report them via GitHub Issues so we can track and resolve them efficiently.  
- For further documentation, see our [Home](./Home.md) page or reference the other panels in this Wiki.

**Thank you for using Mektools!**



