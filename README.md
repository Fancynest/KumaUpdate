# 🐻 KumaUpdate

Welcome to the **KumaUpdate** repository! 🚀

This repository is strictly dedicated to hosting the latest release files and version configurations for **[KumaFlow](https://github.com/Fancynest/KumaFlow)**. It acts as the central update hub to provide over-the-air (OTA) updates and seamless downloads for all users.

## 📦 What's inside?

- `version.json` - The master configuration file that the KumaFlow app checks to detect if a new version is available.
- `*.apk` - The release bundles (Android application packages) for installation.

## ⚙️ How it works
1. The **KumaFlow** app periodically fetches the `version.json` file from this public repository.
2. It compares the current installed version with the `versionCode` in the JSON file.
3. If an update is detected, the app automatically prompts the user to download the latest `.apk` securely.

*Note: This repository does not contain any of the KumaFlow application source code.*

---
*Built with ❤️ for KumaFlow.*
