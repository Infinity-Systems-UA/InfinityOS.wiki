Infinity OS gives simple kernel API. Most standard JS globals (for example: `alert`, `prompt`, `confirm`, `console`, `Notification`, `print`, `location.search`) are adapted to the window manager at runtime — no SDK, no wrappers needed. The main thing to adapt when porting an app is **file I/O**, **Power Management**, **Node runtime** and **WM functions**.
 
---
 
## Kernel variables
 
These are available directly by name in JS files and in the Terminal. In HTML apps, use the getter functions below.
 
| Getter (used in HTML apps) | Variable (used in JS apps and terminal) | Returns |
|---|---|---|
| `parent.getFs()` | `fs` | Mounted filesystem array |
| `parent.getDB()` | `DB_NAME` | Current drive name |
| - | `LAST_DB` | Last drive name |
| `parent.getWM()` | `wm`| Window manager object which is used to create windows (Mostly used in JS). |
| `parent.getWBtheme()` | `wbtheme` | Theme type used when creating window (mostly in JS)|
| `parent.getFileTypes()` | `FILE_TYPES` | Registered MIME types |
| - | `FILE_ASSOC` | Registered associations between apps and file types |
| `parent.getMasterVolume()` | `vol` | Master volume level |
| `parent.getKbrdLayout()` | `currentKeyboardLayout` | Active keyboard shortcuts |
| `parent.getNotification()` | `notificationAPI` | Notification API instance |
| `parent.getCurrLang()` | `currentLang` | Active UI language |
| `parent.getCurrDisk()` | `currentDisk` | Mounted disk (fs source) |
| `parent.getCurrDateLang()` | `dateLang` | Active date/time locale |
| `parent.getDevProps()` | `devProps` | Device properties |
| `parent.getIcns()` | `icns` | System icon set |
| `parent.getFonts()` | `fonts` | Loaded fonts |
| `parent.getUpTime()` | - | System Uptime |
| - | `lastBoot` | Last boot |

## Window entries

redefineAdaptations : function (redefines alert, prompt, confirm, notification, onerror, showOpenFilePicker, showDirectoryPicker, window.open )

redefineNotifications : function

redefineUSB : function

applySystemConfig : function (need an argument - HTML iframe. Used to make apps use global css variables, system font, and few adaptations)

fore : function (restores hidden window)

kill : function (kills wirker or window)

getScreenDiagonalInches : function

buildDevProps : function (makes devProps constant)

safeShutdown : function (uses an object: {restart: true/false}; manages power options excluding screen timeout)

loadTheme : function (loads theme, if set)

applyThemeToUI : function (applies theme if class name or theme name is given)

replaceTextInElements : function

setTaskbarConfig : function

getFileTypes : function

getMasterVolume : function

getKbrdLayout : function

getNotification : function

getCurrLang : function

getCurrDisk : function

getCurrDateLang : function

getDevProps : function

getDB : function

getFs : function

getIcns : function

getFonts : function

getWM : function

getWBtheme : function

getUpTime : function

chKbrdLayout : function

overrideInFrame : function

_ : function (Used to translate strings by key)

addIcon : function

openApp : function

addApp : function

folderExists : function

openMenu : function

handleInspectScreen : function (used to make html snapshots of DOM or whole screen)

getApps : function

isDbClosed : function

dataURLtoBlob : function

getExt : function

serializeFile : function

saveFileToDB : function

loadFsFromDB : function

applyTranslationsToDOM : function

loadLanguage : function

loadBackground : function

loadLayout : function

finishStartup : function (runs autoload scripts, hides the splash screen)

firstStart : function (checks if OOBE should be shown or not)

setupFonts : function

setupExtentions : function

getMaxLS : function

registerApps : function (registers apps and file types whuch can be opened by them aswell as app entry in apps array)

setContentEditableSelection : function

rtfToHtml : function

htmlToRtf : function

Openf : function (opens a file in a window. Requires 2 functions to update a file manager app, usually "null, null", file mime, obliviously file or its path (file.name), and drive type or name)

isFileAllowed : function (checks if the should be shown ir not; used when Files app is opened as file or folder picker)

formatBytes : function

zipFolder : function

unzipFile : function

getMimeType : function

getIcon : function

performRename : function

createIDB : function

unmountDrive : function

mountDrive : function

handleCreateFile : function

getAllFileSizes : function

getIndexedDBUsage : function

updateDiskQuotaUI : function

getDisks : function

node : function

gitClone : function

npmUpdate : function

npmList : function

npmInstall : function

purgeDir : function

deleteFile : function

updateTime : function

drawEditContextMenu : function

updateBattery : function

systemWorkers : object

updateFonts : function

icns : object

sounds : object

ActiveTerminals : object
 
## File system
 
### Create a file
 
```js
const f = new File(["Hello"], "folder/file.extension", { type: "text/plain" });
getFs().push(f); // Use with `parent.` in an HTML file
saveFileToDB(f); // Use with `parent.` in an HTML file
```
 
### Find a file
 
```js
getFs().find(f => f.name == "path/to/file"); // Use with `parent.` in an HTML file
```
 
### Delete a file
 
```js
await deleteFile("path/to/file"); // Use with `parent.` in an HTML file
```
 
### Delete a directory
 
```js
await purgeDir("path/to/dir"); // Use with `parent.` in an HTML file
```
 
### Zip a folder
 
```js
const compress = true;
zipFolder("path/to/folder", compress); // Use with `parent.` in an HTML file
```
 
### Unzip an archive
 
```js
unzipFile("path/to/archive.zip", "where/to/extract"); // Use with `parent.` in an HTML file
```
 
### Load a filesystem from DB
 
```js
loadFsFromDB(); // Loads the media at DB_NAME into `fs`
```
 
---
 
## Opening files and apps
 
### Open a file in a window
 
```js
Openf(null, null, getMimeType(file), file); // Use with `parent.` in an HTML file
```
 
### Get a file's MIME type
 
```js
getMimeType(file); // Use with `parent.` in an HTML file
```
 
### Open an app by name or by path with urlParams (system apps only; to open user apps with urlParams use Openf and provide file path into 4th argument)
 
```js
openApp("Infinity Store"); // Use with `parent.` in an HTML file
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

PowerManager.goToSleep() // Enter sleep mode defined by system power manager
PowerManager.wakeUp() // Exit sleep mode defined by system power manager
PowerManager.pause() // Turn off screen timeout.
PowerManager.resume() // Turn on screen timeout.
```
