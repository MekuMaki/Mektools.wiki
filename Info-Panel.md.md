# Info Panel

The **Info Panel** in Mektools is your quick-access hub for links, updates, and troubleshooting. Here’s a concise overview:

| **Button**            | **Description**                                                                                                                                                        |
|-----------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Support & Links**   | Takes you to the [Mektools Landing Page](https://mektools.carrd.co). Includes the latest download, financial support options, and additional resources.               |
| **Wiki**             | Opens our GitHub Wiki, containing detailed documentation for each button/feature and developer insights.                                                               |
| **Issues**           | Direct link to GitHub Issues for reporting bugs, requesting features, or asking for help.                                                                              |
| **Update Check\*1**   | Manually checks if there’s a newer version on your current Git branch. If an update is found, a **Download** button appears.                                           |
| **Download\*2**       | Fetches the updated source from the matching GitHub branch. Only the `mektools` folder is unzipped into your Blender add-ons directory, then a **Restart** button appears. |
| **Restart\*3**        | Opens a **new** Blender instance and closes the current one, ensuring your newly updated Mektools version is fully loaded.                                            |

---

## Developer Notes

**\*1 Update Check**  
- The plugin compares your local `manifest.json` (storing current version & branch) against the corresponding GitHub branch manifest to see if an update is available.

**\*2 Download**  
- Only the `mektools` folder is moved after unzipping; other files in the repository are not included.

**\*3 Restart**  
- This isn’t a true in-place restart. We open a **new Blender process**, then close the old one.

---

## Summary

- The **Info Panel** centralizes your most important Mektools actions (support, documentation, and updates).  
- If you encounter any issues, please report them through [GitHub Issues](./Issues.md) so we can track and resolve them efficiently.  
- For other documentation needs, see our [Wiki](./Home.md) or the links in this panel.

Thank you for using Mektools!


