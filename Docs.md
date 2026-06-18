# Developer Documentation
 
Infinity OS exposes a minimal kernel API. Most standard JS globals (`alert`, `prompt`, `confirm`, `console`, `Notification`, `print`, `location.search`) are adapted to the window manager at runtime — no SDK, no wrappers needed. The main thing to adapt when porting an app is **file I/O**.
 
---
 
## Kernel variables
 
These are available directly by name in JS files and in the Terminal. In HTML apps, use the getter functions below.
 
| Getter (used in HTML apps) | Variable (used in JS apps) | Returns |
|---|---|---|
| `parent.getFs()` | `fs` | Mounted filesystem array |
| `parent.getDB()` | `DB_NAME` | Current drive name |
| - | `LAST_DB` | Last drive name |
| `parent.getWM()` | wm | Window manager object (Mostly used in JS) |
| `parent.getWBtheme()` | `wbthene` | Theme type used when creating window (mostly in JS)|
| `parent.getFileTypes()` | FILE_TYPES | Registered MIME types |
| `parent.getMasterVolume()` | `vol` | Master volume level |
| `parent.getShortcuts()` | `currentKeyboardLayout` | Active keyboard shortcuts |
| `parent.getNotification()` | `notificationAPI` | Notification API instance |
| `parent.getCurrLang()` | `currentLang` | Active UI language |
| `parent.getCurrDLang()` | `dateLang` | Active date/time locale |
| `parent.getDevProps()` | `devProps` | Device properties |
| `parent.getIcns()` | `icns` | System icon set |
| `parent.getFonts()` | `fonts` | Loaded fonts |
 
---
 
## File system
 
### Create a file
 
```js
const f = new File(["Hello"], "folder/file.extension", { type: "text/plain" });
getFs().push(f);
parent.saveFileToDB(f); // Use without `parent.` in a JS file (not HTML)
```
 
### Find a file
 
```js
getFs().find(f => f.name == "path/to/file");
```
 
### Delete a file
 
```js
await deleteFile("path/to/file");
```
 
### Delete a directory
 
```js
await purgeDir("path/to/dir");
```
 
### Zip a folder
 
```js
const compress = true;
zipFolder("path/to/folder", compress);
```
 
### Unzip an archive
 
```js
unzipFile("path/to/archive.zip", "where/to/extract");
```
 
### Load a filesystem from DB
 
```js
loadFsFromDB(); // Loads the media at DB_NAME into `fs`
```
 
---
 
## Opening files and apps
 
### Open a file in a window
 
```js
Openf(null, null, getMimeType(file), file);
```
 
### Get a file's MIME type
 
```js
getMimeType(file);
```
 
### Open an app by name
 
```js
openApp("Infinity Store");
```
 
---
 
## Terminal commands
 
These run directly in the Infinity OS Terminal.
 
### Git
 
```js
gitClone("https://github.com/user/repo");
```
 
Clones a repository into the filesystem. Equivalent to `git clone`.
 
### Node.js packages
 
```js
npmInstall("package-name");  // Install a package
npmList();                   // List installed packages
npmUpdate();                 // Update all packages
```
 
### Run a JS file in Node mode
 
```js
node("path/to/file.js");
```
 
Runs the file with adapted `fs`, `ws`, and `path` Node libraries.
 
---
 
## Power
 
```js
SafeShutdown({ restart: false }); // Shut down
SafeShutdown({ restart: true });  // Restart
```
 
---
 
## Porting an app
 
Infinity OS adapts the following JS globals at runtime — no changes needed:
 
- `alert(msg)`
- `await prompt(msg)`
- `await confirm(msg)`
- `console.log/warn/error()`
- `new Notification(title, options)`
- `print()`
The only thing to update is **file access**. Replace any native filesystem calls with the kernel file API shown above.
 
**Supported executable formats:** HTML, JS, Node JS (via Terminal).
 
---
 
## Installing apps
 
### From a URL (browser download)
 
1. Paste the file URL into the Infinity Browser address bar and confirm the download.
2. Open **Files**, navigate to your startup drive (see the **About** shortcut on the desktop).
3. Go to `downloads/` and click the `.js` or `.html` file to launch.
### From GitHub
 
```js
gitClone("https://github.com/user/repo");
```
 
Run this in the Terminal with the repository URL.
 
### From a Node library
 
```js
npmInstall("library-name");
```
 
Once installed, create a JS file and import with `require("library-name")`, then run it with `node("your-file.js")`. If the library isn't found, run `npmUpdate()` or restart the system.
 
### From Infinity Store (alternate repository)
 
Infinity Store's default repository is available in Europe, the US, and OmoCity. If you see an error screen (e.g. in China), press **"Connect to custom repository"** and enter a repository URL available in your region.
 
---
 
## Configuration drive
 
The configuration media stores key-value text between reboots. This means you can uninstall an app without losing its keys, addresses, and settings — useful for updates without data loss.
 