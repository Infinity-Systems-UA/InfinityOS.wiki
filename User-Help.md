# User Help
 
Welcome to Infinity OS. This page covers the apps that come with the platform and how to get more of them.
 
---
 
## Built-in apps
 
### Files
 
The system file manager. Supports two storage types: **LS** (local storage) and **IDB** (IndexedDB).
 
For each file or folder, Files shows: name, path, size, and last modified date. For media files it also shows audio duration and photo resolution.
 
You can customize what columns appear — by default only the filename is shown, but **Size** and **Last Modified** can be enabled in Settings. Files starting with `.` are treated as hidden; you can set them to display semi-transparently.
 
To set a wallpaper, right-click any image file in Files and choose **Set as wallpaper**.
 
### Infinity Browser
 
A full browser with a built-in **3-layer proxy** and **Infinity Search** — a search engine with no content filters or censorship.
 
### Terminal
 
Runs JavaScript directly. Use it to install packages, clone repositories, run Node scripts, and interact with the filesystem via kernel commands. See [Developer Docs](Docs) for the full command reference.
 
### OpenF
 
Opens and edits: `.txt`, `.md`, `.docx`, `.rtf`. Views photos and videos. Plays audio.
 
### Settings
 
System-wide configuration. Customize:
- **Theme** — use the built-in Glass (Aero-style) theme, or import any `.theme` file from Windows 95 through 11 (Classic and Aero formats supported).
- **Taskbar** — position (top or bottom) and height (30 px or 35 px).
- **Display columns** in Files.
- **Hidden files** visibility.
### Task Manager
 
Shows running processes and memory usage.
 
---
 
## Ecosystem apps
 
### Infinity Texts
 
A P2P messenger. No account or registration needed — you get a **peerID** on first launch that identifies you. You can send text and files.
 
- Add users to contacts to label them by name.
- Notifications from unknown peers show a red envelope icon, no sound.
- Notifications from contacts show a yellow envelope icon with sound.
File size: **64 KB** (including inline notification sounds and icons).
 
### Infinity Wallet
 
A crypto wallet for **TRX** and **AVAX**.
 
- **Send:** enter an address and amount.
- **Receive:** copy your address.
- **History:** transaction log with emoji icons and easy copy.
- Balance changes trigger a standard system notification sound.
Designed to feel like familiar banking apps — a user in their 70s figured it out without help.
 
### Infinity TV
 
The first open video streaming platform built for Infinity OS.
 
### Grand Mafia 4
 
A 2D top-down action game (~300KB). Supports keyboard, gamepad, and touch controls.
 
- **SaveState™ 1.2** keeps saves stable across reinstalls (1.9 KB per save).
- A dedicated resolution settings menu is planned for a future update.
### VoxelCraft 1.8
 
A 3D voxel game. For best performance, reduce the map generation size in the settings. Supports keyboard, gamepad, and touch controls. A map generation settings menu is planned.
 
### Google Gemini (Infinity Store)
 
The Gemini AI assistant, ported for Infinity OS with system integrations. Useful for automating code writing, file creation, and private conversations.
 
---
 
## Installing apps
 
### From Infinity Store
 
Open **Infinity Store** from the desktop or system menu. Browse or search for an app, then click **Install**.
 
> If you see an error screen (common in regions that block the default repository), press **"Connect to custom repository"** and enter a repository URL available in your region.
 
### From a direct URL
 
1. Paste the `.html` or `.js` file URL into the Infinity Browser address bar.
2. Confirm the download when prompted.
3. Open **Files**, go to your startup drive (check the **About** shortcut on the desktop to find it).
4. Navigate to `downloads/` and click the file to launch it.
### From GitHub
 
1. Open the **Terminal**.
2. Run: `gitClone("https://github.com/user/repo")`
### From a Node library
 
1. Open the **Terminal**.
2. Run: `npmInstall("library-name")`
3. Create a `.js` file, import with `require("library-name")`, then run it with `node("your-file.js")`.
4. If the library isn't found, run `npmUpdate()` or restart Infinity OS.
---
 
## Notifications and sound
 
Infinity OS uses adapted JS notification APIs. Apps that integrate with the system (Infinity Texts, Infinity Wallet) use standard notification sounds and system-level display — you don't need to keep apps in focus to receive alerts.
 
---
 
## Storage
 
Files are saved on the **Infinity_OS_FS** partition by default. You can create additional partitions to isolate data between apps or projects. The **configuration drive** stores settings as key-value pairs and persists them across reboots and app reinstalls.
 
The encrypted filesystem (**inffs26**) is not visible to the host OS or any other operating system. Your data cannot be read outside of Infinity OS.
 