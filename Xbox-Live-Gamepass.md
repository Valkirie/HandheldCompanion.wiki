**This guide explains how to create a profile for Xbox Live Gamepass games.**

## Using Quicktools (while your game is running)
- Summon Quicktools menu either using a hotkey or by right clicking on HC tray icon.
- Navigate to the Profile page and tick per-game profile.

![image](https://github.com/Valkirie/HandheldCompanion/assets/934757/5498828c-5329-4d7e-9b51-7aa5168af26b)

## Using main window
* Navigate to the Profile page from the navigation menu.
* At the top, click on "Create a new profile" button.
* Navigate to the desired game installation folder (commonly C:\Program Files\WindowsApps\).
* Set the filter to UWP manifest (AppxManifest.xml).
* Pick your game manifest.

![image](https://github.com/Valkirie/HandheldCompanion/assets/934757/f1499a48-4909-4840-86b2-4c5ae35d1ed3)

## Known issues
Microsoft enforce super strong securities to its gamepass folders. Therefore it's usually not possible to target the actual game executable nor deploy files inside the game folder, thus preventing from using the Extented Compatibility profile option.