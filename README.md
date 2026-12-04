<div align="center">

<img src="get-etv-banner.png" alt="GET ETV official logo" width="420">

# GET ETV

### Personalized Entertainment

Free, customizable entertainment for Windows, Android, Android TV and Google TV, with a Navy-inspired identity.

![Version](https://img.shields.io/badge/Version-2.14.0-blue)
![Build](https://img.shields.io/badge/Build-17-blue)
![Windows](https://img.shields.io/badge/Windows-x64-0078D4)
![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84)
![License](https://img.shields.io/badge/License-GPLv3-green)
![Price](https://img.shields.io/badge/Price-Free-brightgreen)

## Official Downloads

[![Windows](https://img.shields.io/badge/Download-Windows_Installer-0078D4?style=for-the-badge&logo=windows)](https://github.com/badbubba-10000/GET-ETV-Releases/releases/latest)

[![Android](https://img.shields.io/badge/Download-Universal_Android_APK-3DDC84?style=for-the-badge&logo=android)](https://github.com/badbubba-10000/GET-ETV-Releases/releases/latest)

[Latest Release](https://github.com/badbubba-10000/GET-ETV-Releases/releases/latest) | [All Releases](https://github.com/badbubba-10000/GET-ETV-Releases/releases) | [Report an Issue](https://github.com/badbubba-10000/GET-ETV-Releases/issues)

</div>

---

## About GET ETV

GET ETV is a free entertainment player combining customizable dashboards, appearance controls, media organization and playback with its own Navy-inspired identity. Users can personalize their experience without changing the official application name, logo or icon.

GET ETV does not supply IPTV subscriptions or entertainment content. Bring your own authorized media sources.

## Release Information

| Information | Details |
|---|---|
| Stable version | 2.14.0 |
| Build | 16 |
| Release name | Adaptive Experience Update |
| Release tag | `v2.14.0+17` |
| Distribution | GitHub Releases |
| License | GNU GPLv3 |
| Price | Free |

## What's New in Build 17

- Full vertically scrollable Movies and Series catalogs, including category browsing.
- Twelve catalog presentation modes and independent Movies and Series layout preferences.
- Expanded entertainment organization, collections, watchlists and discovery controls.
- Redesigned Settings and appearance workspaces, preset previews and color controls.
- Device-specific appearance preferences and improved appearance recovery workflows.
- Optional appearance-only update reset and clearer factory reset controls.
- Catalog, download interface and navigation improvements.

See the [release notes](https://github.com/badbubba-10000/GET-ETV-Releases/releases/tag/v2.14.0%2B16) for details.

## Features

### Entertainment

- User-supplied IPTV sources and Xtream Codes-compatible accounts.
- Live TV, movie and series browsing and playback.
- Favorites, viewing history, collections and watchlists.
- Current and upcoming program information and background EPG processing.
- DVR and recording management, subject to source compatibility.
- Download management and available media information and ratings.

Unlike BattleStation TV, GET ETV does not expose a dedicated TV Guide screen or Guide timeline.

### Movies and Series Display Options

| Display mode | Description |
|---|---|
| Auto Grid (default) | Responsive poster columns |
| Small Posters | Higher poster density |
| Medium Posters | Balanced poster size |
| Large Posters | Larger artwork |
| Extra Large Posters | Maximum artwork visibility |
| Landscape Cards | Wide artwork |
| Compact List | Compact title browsing |
| Detailed List | Available media details |
| Text Only | Browsing without artwork |
| Cover Flow | Horizontal poster browsing |
| Category Shelves | Category-based rows |
| Custom Grid | Adjustable poster width, spacing and columns |

### Personalization

- Customizable dashboards and widgets.
- Adjustable interface colors and backgrounds.
- Appearance presets, profiles, theme import and export.
- Device-specific layout preferences and discoverable appearance rewards.
- Navy-inspired application identity.

### Software Updates and Recovery

- Integrated GitHub release checks and manual update checks.
- Configurable update notifications and compatible package selection.
- Download checksum verification and platform-specific installation workflows.
- Backup and recovery options, including optional appearance-only reset during supported update workflows.

## Supported Platforms

| Platform | Status | Installation package |
|---|---|---|
| Windows 10/11 x64 | Supported | Windows Setup EXE |
| Android phones | Supported | Universal APK |
| Android tablets | Supported | Universal APK |
| Android TV | Supported | Universal APK |
| Google TV | Supported | Universal APK |
| Android x86-64 emulators | Supported architecture | Universal APK |
| Linux desktop | Planned — not yet available | — |
| Windows 32-bit | Not supported | — |
| Windows ARM64 | No native build | — |
| Apple platforms | Not distributed | — |
| Roku | Not supported | — |

### Android Architectures

| Architecture | Included in universal APK |
|---|---|
| ARM32 (`armeabi-v7a`) | Yes |
| ARM64 (`arm64-v8a`) | Yes |
| x86-64 (`x86_64`) | Yes |
| x86 32-bit | No |

Android 8.0 (API 26) or newer is required. Device, playback and provider compatibility may vary.

## Installation

Download from the [official Releases page](https://github.com/badbubba-10000/GET-ETV-Releases/releases/latest). Each release provides one Windows installer and one universal Android APK; separate mobile and TV APKs are no longer distributed for Build 17.

### Windows

1. Download the Windows Setup EXE and its checksum.
2. Close the existing application if updating.
3. Verify the file and run the installer.
4. Follow the setup prompts.

Windows may display a publisher security warning if the installer is not signed by a trusted Windows publisher. Verify the download and its origin before proceeding.

### Android Phones and Tablets

1. Download the universal APK.
2. Open it with Android's package installer.
3. Allow installation from the selected source if required.
4. Install over an existing compatible installation to retain data. Back up important settings first.

### Android TV and Google TV

Use the **same universal APK**. Transfer or download it to your device and open it with a compatible package installer. The interface adapts to supported device layouts.

## SHA-256 File Verification

Each release provides individual `.sha256` files and a combined `SHA256SUMS.txt`. These help detect incomplete or altered downloads; they are not substitutes for a trusted source or digital signature.

For example, in PowerShell, from the folder containing the downloaded file:

```powershell
Get-FileHash .\GET-ETV-2.14.0-Build-17-Setup.exe -Algorithm SHA256
Get-FileHash .\GET-ETV-2.14.0-Build-17.apk -Algorithm SHA256
```

Compare the results with the published checksums. If they differ, do not install the file.

## Privacy

GET ETV is designed without developer-operated advertising or usage analytics. Network communication may occur for configured IPTV sources, GitHub updates, optional cloud functionality and supported media information services. Never publish IPTV credentials, passwords, authentication tokens or other private information.

## IPTV Disclaimer

GET ETV is a media player only. It does not provide, host, sell or distribute IPTV subscriptions, channels, movies or television series. Users must supply authorized sources and comply with applicable laws and provider terms.

## Open Source and Attribution

GET ETV is derived from [BattleStation TV](https://github.com/badbubba-10000/BattleStation-TV) and [IPTVMac](https://github.com/Goelir/IPTVMac), originally developed by Goelir and contributors.

Applicable original copyright notices, GNU GPLv3 licensing, modification notices and third-party acknowledgements remain in force. GET ETV is independently maintained and is not endorsed by the original IPTVMac developers.

Corresponding source for distributed GPL-covered software must be made available in accordance with the license. GitHub-generated source archives should not be assumed to contain the complete corresponding application source. Contact the maintainer through the repository for source availability; do not submit private credentials.

## Distribution and Support

This repository is the official public distribution location for GET ETV. Private development infrastructure is separate from the public release repository.

For reproducible problems, use [GitHub Issues](https://github.com/badbubba-10000/GET-ETV-Releases/issues) and include the application version, device model and operating system. Review the release notes for limitations. Never include sensitive account information.

---

<div align="center">

**GET ETV**

Free. Customizable. Navy-inspired.

</div>

<!-- BUILD17-SUPPORT-START -->
## Adaptive Experience Update - 2.14.0+17 (Beta)

| Platform | Channel | Download |
|---|---|---|
| Windows x64 | Beta | [GET-ETV-2.14.0-Build-17-Setup.exe](https://github.com/badbubba-10000/GET-ETV-Releases/releases/download/v2.14.0+17/GET-ETV-2.14.0-Build-17-Setup.exe) |
| Android universal | Beta | [GET-ETV-2.14.0-Build-17.apk](https://github.com/badbubba-10000/GET-ETV-Releases/releases/download/v2.14.0+17/GET-ETV-2.14.0-Build-17.apk) |

[Checksums](https://github.com/badbubba-10000/GET-ETV-Releases/releases/download/v2.14.0+17/SHA256SUMS.txt) | [Corresponding source](https://github.com/badbubba-10000/GET-ETV-Releases/releases/download/v2.14.0+17/GET-ETV-2.14.0-Build-17-Corresponding-Source.zip)

## Installation and updates

**Windows:** Download the Setup EXE, close the running application, run setup and review the legal notice and license. Back up important settings before updating.

**Android / Android TV / Google TV:** Download the universal APK from this repository. On compatible devices, allow installation from the trusted app used to open the APK. Install over the existing signed application if compatible; do not uninstall first without a backup.

**Beta updates:** These releases are prereleases. If the app offers a beta update channel, enable it to receive beta updates; otherwise download the matching package manually. Never install the other edition as an update.

## Frequently asked questions and troubleshooting

| Question or problem | What to try |
|---|---|
| Does GET ETV include subscriptions or channels? | No. Supply your own authorized playlist or provider account. |
| My playlist says expired. | Verify the expiration with your IPTV provider. The app cannot renew a provider subscription. |
| My playlist is stuck syncing. | Allow large libraries time to load. If progress is frozen, close and reopen the app, then retry syncing. |
| My playlist will not load. | Check the provider URL, credentials, internet connection and provider service status. |
| One channel or movie will not play. | Try another stream. If only one fails, ask your provider about that stream. |
| Playback buffers. | Check the network, try another stream and restart the app. |
| TV guide is empty. | Refresh the EPG and confirm your provider supplies guide data. |
| Artwork is missing. | Refresh the library and check metadata settings and network access. |
| Settings are not syncing. | Check your sync account, connection and selected sync options. |
| APK will not install. | Check device compatibility, storage, package signature and permission to install from the trusted source. |
| How do I report a problem? | Include version, platform, steps to reproduce and sanitized diagnostics. Never post passwords, tokens or playlist URLs containing credentials. |
| Is this a finished release? | No. It is beta software; bugs and compatibility issues remain possible. |

## Privacy and licensing

Review the application Legal & Privacy notice and applicable license documents. IPTV content is not included. Back up settings before resetting data. Applicable GPL rights and third-party license terms remain unaffected. Source and checksums are linked above.

<!-- BUILD17-SUPPORT-END -->
