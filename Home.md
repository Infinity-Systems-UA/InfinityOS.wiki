# Infinity OS
 
**Infinity OS** is operating system built on a JS/HTML/CSS stack (not web-based because ISO is present, only UI is in JS). It is a standalone software product developed by Infinity Systems, with development of the current implementation starting on **October 12, 2025**.
 
The core philosophy: *an OS that works for the user, not against them* — built around simplicity, privacy, and security by design.
 
---
 
## What makes it different
 
- **Encrypted filesystem (inffs26)** — invisible to the host OS and kernel. Your files stay yours.
- **Built-in 3-layer proxy** — in the browser, in the system, and across apps.
- **No-filter app store** — Infinity Store distributes apps without legal or ethical content restrictions.
- **Familiar UI** — window manager with Windows-like behavior, double-click to maximize, right-side controls, color-coded buttons with hover icons. Supports `.theme` files from Windows 95 through 11 (Classic and Aero).
- **Full input support** — desktop (keyboard + mouse), touch, and gamepad across the platform.
- **No SDK required** — standard JS globals (`alert`, `prompt`, `confirm`, `console`, `Notification`) are adapted to the window manager at runtime.
---
 
## Ecosystem
 
Infinity OS ships with a growing suite of first-party apps:
 
| App/Function | Description |
|---|---|
| **Files** | File manager supporting LS and IDB drive types. Includes editing and file viewing function - Openf|
| **OpenF** | Editor and viewer for txt, md, docx, rtf, images, video, audio |
| **Calculator** | System calculator |
| **Clock** | System clock |
| **Settings** | System settings |
| **Task Manager** | Process and memory overview |
| **Infinity Store** | App store |
| **Terminal** | JS-capable terminal |
| **Infinity Texts** | P2P messenger, no registration required |
| **Infinity Wallet** | Crypto wallet (TRX, AVAX) |
| **Infinity TV** | Open video streaming platform |
 
---
 
## Where to go next

- 👤 **[User Help](User-Help)** - Learn about the ecosystem apps and how to install software.
- 🛠️ **[Developer Documentation](Developer-Documentation-(JavaScript))** - General Kernel API reference, terminal commands, and porting guide.
  - 🪟 **[Building Window Managers for Infinity OS](https://github.com/Infinity-Systems-UA/InfinityOS/wiki/Developer-Guide:-Building-Window-Managers-for-Infinity-OS)** - Guide on building a Window Manager.