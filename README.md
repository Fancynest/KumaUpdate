# 🐻 KumaUpdate

Welcome to the **KumaUpdate** repository! 🚀

This repository is strictly dedicated to hosting the `.apk` files for minor updates and patches of **[KumaFlow](https://github.com/Fancynest/KumaFlow)**. It acts as a storage bucket for OTA (Over-The-Air) update downloads.

## ⚙️ How it works
1. The **KumaFlow** app checks for updates via the `version.json` file hosted in the main release repository (`kumaflow-releases`).
2. Inside that `version.json`, the `downloadUrl` points directly to the latest `.apk` file uploaded in **this** repository.
3. The app downloads the APK from here and prompts the user to install the patch seamlessly.

*Note: This repository does not contain any application source code or version configurations, only the raw APK files.*

---
*Built with ❤️ for KumaFlow.*
