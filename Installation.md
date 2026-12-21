# Installation

[Version 0.1.0-preview.2](https://github.com/tokyo-rights-service/nanshe/releases/tag/v0.1.0-preview.2) is a preview. Windows installers are unsigned and have not been tested on Windows hardware. A Mac disk image requires a build on Apple silicon. No automatic update service is included.

| Computer | Target |
| --- | --- |
| Windows on an Intel or AMD processor | [x64](https://github.com/tokyo-rights-service/nanshe/releases/download/v0.1.0-preview.2/nanshe-0.1.0-preview.2-windows-x64-setup.exe) |
| Windows on an Arm processor | [ARM64](https://github.com/tokyo-rights-service/nanshe/releases/download/v0.1.0-preview.2/nanshe-0.1.0-preview.2-windows-arm64-setup.exe) |
| Mac with Apple silicon | arm64 |

## Windows

Before running setup, compare the installer with its matching SHA-256 file. For example, run `Get-FileHash .\nanshe-0.1.0-preview.2-windows-x64-setup.exe` in PowerShell. A checksum detects changes to a file. It does not establish the publisher's identity. Leave operating system protections enabled.

Setup installs for the current account under `%LOCALAPPDATA%\Programs\nanshe` and adds a Start menu shortcut. Close the app before upgrading or uninstalling. Remove it through Installed apps in Windows Settings.

## Mac

The developer packaging script creates an ad hoc signed app for local validation. It has no Developer ID signature or notarization. To run from a source checkout, follow [[Build and test|Build-and-test]]. A locally installed app can be removed from Applications.

## Display language

Open the gear at the top right and choose **Settings → Language**. The new language applies to all tabs immediately. Available languages are English, Japanese, Simplified Chinese and Korean. Unsupported system languages use English. Choose **System default** to clear the override.

Your preference is stored in `%APPDATA%\nanshe\language` on Windows and `~/Library/Application Support/nanshe/language` on Mac by default. Removing the preference file restores automatic selection. The theme and folder width are stored alongside it. Registered [[patterns|Patterns]] are stored alongside these preferences. Open tabs, input paths and unsaved plans are session-only.
