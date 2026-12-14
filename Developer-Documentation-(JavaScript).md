Infinity OS gives simple kernel API. Most standard JS globals (for example: `alert`, `prompt`, `confirm`, `console`, `Notification`, `print`, `location.search`, `documentPictureInPicture`) are adapted to the window manager at runtime — no SDK, no wrappers needed, no 'parent.' - Everything is written into runtime. The main thing to adapt when porting an app is **file I/O**, **Power Management**, **Node runtime** and **WM functions**.
 
---
 
## Kernel variables
 
These are available directly by name in JS files and in the Terminal. In HTML apps, use the getter functions below.
 | Getter (used in HTML apps) | Variable (used in JS apps and terminal) | Returns |
|---|---|---|
| `parent.getFs()` | `fs` | Mounted filesystem array |
| `parent.getDB()` | `DB_NAME` | Current drive name |
| - | `LAST_DB` | Last drive name |
| `parent.getWM()` | `wm` | Window manager object used to create and manage windows |
| `parent.getWBtheme()` | `wbtheme` | Window border/theme style used when creating windows |
| `parent.getFileTypes()` | `FILE_TYPES` | Registered MIME/file types |
| - | `FILE_ASSOC` | Registered associations between apps and file types |
| `parent.getUrlAssoc()` | `URL_ASSOC` | Registered URL protocol associations |
| `parent.getMasterVolume()` | - | Master volume level |
| `parent.getKbrdShortcutsLayout()` | `currentKeyboardLayout` | Active keyboard shortcuts/layout |
| `parent.getNotification()` | `notificationAPI` | Notification API instance |
| `parent.getCurrLang()` | `currentLang` | Active UI language |
| `parent.getCurrDisk()` | `currentDisk` | Currently mounted disk (filesystem source) |
| `parent.getCurrDateLang()` | `dateLang` | Active date/time locale |
| `parent.getDevProps()` | `devProps` | Device properties |
| `parent.getPerms()` | `permissions` | Granted application permissions |
| `parent.getIcns()` | `icns` | System icon set |
| `parent.getFonts()` | `fonts` | Loaded fonts |
| `parent.getUpTime()` | - | System uptime (milliseconds since last boot) |
| - | `lastBoot` | Boot timestamp (milliseconds since Unix epoch) |
| `parent.getSysWorkers()` | `window.systemWorkers` | Registered system Web Workers |
| `parent.getMutObsrvs()` | `window.systemObservers` | Registered system `MutationObserver` instances |
| `parent.getPwrMan()` | `PowerManager` | Power management API |
| `parent.getWlanUtils()` | `WlanUtils` | WLAN management API |
| `parent.getBTUtils()` | `BluetoothUtils` | Bluetooth management API |
| `parent.getScreenCaptUtils()` | `screenCaptUtils` | Screen Capture API alternative |
| `parent.getDesktopIcons()` | `desktopIcons` | Desktop icon registry/list |
| `parent.getArch()` | - | Approximate CPU architecture |
| `parent.npmList()` | `installedpkg` | Installed NPM/NodeJS packages |
| `parent.getWASM()` | `window.wasm` | Exported WASM functions |
| `parent.getLocState()` | `locatorState` | Location state. If false - geolocation is inaccessible. |
| `parent.get12HrDisplayMode()` | - | 12-hour display mode: true or false | 
| `parent.getRunningApps()` | `runningApps` | Running HTML apps | 
| `parent.getUsedGadgets()` | `usedGadgets` | Desktop widgets (added) | 
| `parent.getGadgets()` | `getGadgets` | Desktop gadgets (in `system/gadgets`) | 
| `parent.getCursors()` | `window.curs` | System cursors | 
| `parent.getGlobalMediaMeta()` | `window.globalMediaMeta` | Current track metadata (globalized Media Session) | 
| `parent.getMediaActionHandlers()` | `window.globalMediaActionHandlers` | Current media keys handlers (globalized Media Session) | 

## General (use parent. if in HTML)

### getScreenRefreshRate
```js
await getScreenRefreshRate(fix)
```

Returns screen refresh rate in Hz.
fix - defaults to true. If false - returns raw value, if true - returns nearest standard rate. 

### AddIcon
```js
addIcon(name, icon, onclick, { isRequiredIcon = false, isShortcut = false })
```
Adds icon to the desktop, some Window Managers (like WinBox and MobileShell from December 3rd) support the 4th attribute, others just skip it. Avalibale in Infinity OS 24102026 or newer.
name - string name.
icon - icon URL or variable.
onclick - function which be called when icon is clicked.
isRequiredIcon - makes user unable to remove, and move the icon.
isShortcut - adds small badge with an arrow.

### OpenApp
```js
openApp(name, args)
```
name - can be object or string (see `apps` in terminal).
args - args given to the system app. E.g. ```openApp('settings', 'keyboard')```


## File system
 
### Mount drive
```js
await mountDrive(name, version, mode, force) 
// Version is INT. Only for IDBs. Optional.
// Mode is STR. Only 'readonly' or 'readwrite' or 'versionchange';
// Force is BOOL. Used on boot. Optional. Defauts to false. Makes an IDB, if not found by name and startupDiskType is 'indexedDB'.
```

### Unmount drive
```js
await unmountDrive(name)
```

### Format drive
```js
await formatDrive(name)
```

### Change drive operation mode
```js
changeDriveMode(mode) // Mode is STR. Only 'readonly' or 'readwrite' or 'versionchange';
```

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
await purgeDir("path/to/dir", false); // Use with `parent.` in an HTML file. True to show a progress window. Optional.
```
 
### Zip a folder
 
```js
const compress = true;
zipFolder("path/to/folder", compress); // Use with `parent.` in an HTML file
```
 
### Unzip an archive
 
```js
unzipFile("path/to/archive.zip", "where/to/extract", false); // Use with `parent.` in an HTML file. True to show a progress window. Optional.
```
 
### Load a filesystem from DB
 
```js
loadFsFromDB(); // Loads the media at DB_NAME into `fs`
```
 
---
 
## Opening files and apps
 
### Open a file in a window
 
```js
Openf( getMimeType(file), file, false); // Use with `parent.` in an HTML file. 3rd argument tells system core to use default app or not (useful when uts needed to open a file to run it, not in 3rd party editor)
```
 
### Get a file's MIME type
 
```js
getMimeType(file); // Use with `parent.` in an HTML file
```
 
### Open an app

By name or by path with urlParams (system apps only; to open user apps with urlParams use Openf and provide file path into 2nd argument)
 
```js
openApp("Infinity Store"); // Use with `parent.` in an HTML file
```
 
### Git
 
```js
gitClone("https://github.com/user/repo");
```
 
Clones a repository into the filesystem. Equivalent to `git clone`. 

 
## Power
 
```js
SafeShutdown({ restart: false }); // Shut down
SafeShutdown({ restart: true });  // Restart

PowerManager.goToSleep() // Enter sleep mode defined by system power manager
PowerManager.wakeUp() // Exit sleep mode by system power manager
PowerManager.pause() // Turn off screen timeout.
PowerManager.resume() // Turn on screen timeout.
PowerManager.setScreenBrightness(val/max) // Set screen brightness. Avaliable from Infinity OS 02122026.
```

## WLAN

```js
await getWlanUtils().list() // List avaliable networks. Throws an error, if no adapter avaliable.

/*
root@infinity-os $> getWlanUtils().list()
[
  {
    "ssid": "Name here",
    "signal": 96,
    "security": "WPA2",
    "active": true // False if not connected
  }
]
root@infinity-os $>
*/

await getWlanUtils().disconnect() // Disconnects from active WiFi network
await getWlanUtils().connect(network.ssid, password); // Connects to WiFi netword by it's SSID and passphrase
```

## Bluetooth
Due to limited functionality of WebBluetooth API we suggest to use BluetoothUtils instead.
```js
await getBTUtils().list() // Lists Bluetooth devices
/*
root@infinity-os $> BluetoothUtils.list()
[
  {
    "mac": "30:0E:D5:7D:85:78",
    "name": "Wireless Controller",
    "connected": false,
    "paired": true
  }
]
root@infinity-os $>
*/

await getBTUtils().scan(5) // Scan Bluetooth devices within given timeout in seconds
await getBTUtils().connect(mac) // Connects to the device by MAC address
await getBTUtils().pair(mac) // Pairs with the device by MAC address
await getBTUtils().power(true) // Turns on/off the Bluetooth adapter
await getBTUtils().disconnect(mac) // Disconnects from the device by MAC address
await getBTUtils().status // Gets Bletooth adapter status which can be true or false
```

## screenCaptUtils
Because there are not way to prevent runtime from showing capture dialog we suggest using screenCaptUtils.capture and screenCaptUtils.download to operate screen capturing.
```js
await getScreenCaptUtils().capture() // Captures the screen and returns Blob.
await getScreenCaptUtils().download('downloads/scr.png') // Captures the screen and downloads File with given name (path).
```

## Progress Window
Progress window is made to show windowed progress bar showing copying, deleting, etc. 
```
const prg = new progress(title, value, max) // Max value is optional. Defaults to 100. Title is optional. Defaults to localized 'loading...'
prg.setMax(2011);
prg.oncancel = ()=> alert('GF')

prg.setTitle('Downloading')
prg.setValue(12);

function fn(){
alert('Cancelled!");
}

prg.setOnCancel(fn);

prg.setTitle('May')
prg.setValue(5);

prg.setTitle('Applying')
prg.setValue(2011);

prg.close(); 
```


## Requesting autoload
Regular websites and webapps don't have ability to open automatically, so we have made an API, so apps made for Infinity OS can do it:
```
requestAutoload()
```
It basically opens confirmation window just like any other native permission window in the system.
User can allow or deny the request.

## Requesting Background Activity
Regular websites and webapps don't have ability to ask for a permission to run in background if they don't use workers or other complicated methods, so we have made an API, so apps made for Infinity OS can do it:
```
requestBackgroundActivity()
```
It basically opens confirmation window just like any other native permission window in the system.
User can allow or deny the request.


# Shared libraries documentation

```js
refreshLibs(); 
```

Updates all Node and WASM libraries.

## WASM shared libraries
```js
libUpdate(); // Update libraries list from system/shared/.
libList(); // List WASM shared libraries
```


## NodeJS runtime

### Core

```js
await getNodeEnv(); // Loads Node Environment (called on boot)
getNodeEnvSync(); // Sync access. Only valid after getNodeEnv() has been awaited at least once
```
### Packages
 
```js
npmInstall("package-name");  // Install a package. Shell equivalent - 'npm install'.
npmList();                   // List installed packages. Shell equivalent - 'npm list'
npmUpdate();                 // Update all packages. Shell equivalent - 'npm update'
```
 
### Run a JS file in Node mode
 
```js
node("path/to/file.js");
```
 
Runs the file with adapted `fs`, `ws`, `events` and `path` Node libraries.

## Gadgets (Infinity OS 03122026 and up) 

Gadgets are MS Windows mini-web-apps which are shown on desktop. Infinity OS support the original 2006 'Gadget' file format crucial metadata like author, name, version, and base with src and type attributes. Currently only WinBox (default) and mobileShell (partially) support Gadgets.

## Gadget.loadAll()
Loads all of the `.gadget` files from `system/gadgets/` folder into `gadgets` array.

## Gadget.add(name, {x,y,title})
Added a desktop gadget. Persists in `gadgets` Local Storage key and in `usedGadgets` array.
