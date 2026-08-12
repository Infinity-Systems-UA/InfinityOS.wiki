Welcome to Infinity OS. This page covers the system basics, apps that come with the platform and how to get more of them.
 
 
## Features for basic users out of the box
 
### Files
 
The system file manager. Supports two storage types: **LS** (local storage) and **IDB** (IndexedDB).
 
For each file or folder, Files shows: name, path, size, and last modified date. For media files it also shows audio duration and photo resolution.
 
You can customize what columns appear — by default only the filename is shown, but **Size**, **type** and **Last Modified** can be enabled in Settings. Files starting with `.` are treated as hidden; if 'show hidden files' option is checked, you will see them as semi-transparent.
 
To set a wallpaper, right-click any image file in Files and choose **Set as BG**.
 
### Terminal
 
Runs JavaScript directly. Use it to install packages, clone repositories, run Node scripts, and interact with the filesystem via kernel commands. See [Developer Docs](Developer-Documentation-(JavaScript)) for the full command reference.
 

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
File size: **70 KB** (including inline notification sounds and icons).
 
### Infinity Wallet
 
A crypto wallet for **TRX** and **AVAX**.
 
- **Send:** enter an address and amount.
- **Receive:** copy your address.
- **History:** transaction log with emoji icons and easy copy.
- Balance changes trigger a standard system notification sound.
Designed to feel like familiar banking apps — a user in their 70s figured it out without help.
 
### Infinity TV
 
The first open video streaming platform (second is YouTube) built for Infinity OS.
 
---
 
## Installing apps
 
### From Infinity Store
 
Open **Infinity Store** from the desktop or system menu. Browse or search for an app, then click **Install**.
 
> If you see an error screen (common in regions that block the default repository), press **"Connect to custom repository"** and enter a repository URL available in your region.
 
### From GitHub
 
1. Open the **Terminal**.
2. Run: `gitClone("https://github.com/user/repo")`
### From a Node library
 
1. Open the **Terminal**.
2. Run: `npmInstall("library-name")`
3. Create a `.js` file, import with `require("library-name")`, then run it with `node("your-file.js")`.
4. If the library isn't found, run `npmUpdate()` or restart Infinity OS.
 
---
 
## Storage
 
Files are saved on the **Infinity_OS_FS** partition by default. You can create additional partitions to isolate data between apps or projects. The **configuration drive** stores settings as key-value pairs and persists them across reboots and app reinstalls.
 
The encrypted filesystem (**inffs26**) is not visible to any other operating system by default. Your data cannot be read outside of Infinity OS.
## Keyboard shortcuts

### Combinations

| Scope | Action / Description | Mac Shortcut | Windows Shortcut |
| :--- | :--- | :--- | :--- |
| **System** | Open Files app | `⌘ + E` | `Win + E` |
| **System** | Open Run Dialog | `⌘ + Space` | `Win + R` |
| **System** | Open Terminal app | `Ctrl + Option + T` | `Ctrl + Alt + T` |
| **System** | Save / Print / Find | `⌘ + S` / `⌘ + P` / `⌘ + F` | `Ctrl + S` / `Ctrl + P` / `Ctrl + F` |
| **System** | Restart *(Desktop Menu)* | `⌘ + R` | `Ctrl + R` |
| **System** | Shutdown *(Desktop Menu)* | `⌘ + W` | `Ctrl + W` |
| **Window** | Close Active Window (WinBox) | `Option + F4` | `Alt + F4` |

### Text editing

| Scope | Action / Description | Mac Shortcut | Windows Shortcut |
| :--- | :--- | :--- | :--- |
| **Text** | Undo | `⌘ + Z` | `Ctrl + Z` |
| **Text** | Redo | `⌘ + Shift + Z` | `Ctrl + Shift + Z` |
| **Text** | Cut | `⌘ + X` | `Ctrl + X` |
| **Text** | Copy | `⌘ + C` | `Ctrl + C` |
| **Text** | Paste | `⌘ + V` | `Ctrl + V` |
| **Text** | Select All | `⌘ + A` | `Ctrl + A` |

### Single-key shortcuts

| Scope | Action / Description | Mac Shortcut | Windows Shortcut |
| :--- | :--- | :--- | :--- |
| **System** | Open System Menu | `⌘` | `Win` |
| **System** | Volume Down (-5%) | `F11` | `Volume Down` |
| **System** | Volume Up (+5%) | `F10` | `Volume Up` |
| **Text / File** | Delete | `Del` | `Del` |