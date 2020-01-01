# 1.3.2.0

### Added two new options for importing load orders:

##### File -> Import Mod Order From Save (CTRL + O)

Imports the active mod order from save files. TODO: Display missing mods.

##### File -> Import Mod Order From File (CTRL + Shift + O)

Imports mod orders from json files.

### Misc

* Drag & drop functionality no longer activates on empty space.
* Added error handlers when attempting to copy workshop mods, in case a file may be locked (i.e. by the game or Divinity Engine 2).

# 1.3.1.1

* Quick fix for layout event handlers not disposing properly (error occured in 1.3.1.0 when closing the update view).

# 1.3.1.0

* Tweaked button colors for better dark/light theme readability.
* The mod grids will auto-size the name column upon load/refreshing.
* GoG DOS2 installation pathways should now be detected (needs testing!).

# 1.3.0.1

* Tweaked the Updates button for better dark/light theme readability.

# 1.3.0.0

* Added new dark/light theme support (Settings -> Toggle Dark/Light Mode).
* Added a new app icon.
* The mod list and tooltip now display a mod's type (Addon, Adventure) and target modes (Story, GM, Arena).
* Refreshing is now done asynchronously.

## Filters

Both active and inactive mod lists can now be filtered. Filters search by the mod's name by default, but any property can be filtered using @ symbols. For example:
```
@Author Odin @Mode GM
```
This would filter mods that contain "Odin" for the author, and have GM mode as a target.

Values you want to search for with spaces should be wrapped in quotes:
```
@Name "Definitive Edition" @Mode "Arena"
```

[![Filtering](https://giant.gfycat.com/TornColdHoverfly.gif)](https://gfycat.com/TornColdHoverfly)

# 1.2.0.1

* Fixed crashing when opening the preferences or about window a second time.
* Fixed mod updates not populating the list.
* Fixed exported zip archives having a bad header.
* The About Window can now be closed with the same keybind that opens it (F1).

# 1.2.0.0

## Export Active Mods to Zip

The mods in your active order can be package and exported to a zip file of your choosing (File -> Export Active Mods, or use the shortcut buttons). This will also export editor mods to a .pak file for the zip.

[![Exporting Active Mods to a Zip](https://giant.gfycat.com/FearlessSpiritedGerenuk.gif)](https://gfycat.com/fearlessspiritedgerenuk)

## Mod Updater Panel

If the DOS2 Steam Workshop folder is found (or set), the mod manager will check the current paks within that folder with your paks in your mods folder. Pending updates will display on the updater button, and you can click on it to open the new update panel, for automatically copying in new updates.

[![Updating Workshop Mods](https://giant.gfycat.com/CreamyBasicIndianrockpython.gif)](https://gfycat.com/creamybasicindianrockpython)

## Auto-Updating

DivinityModManager can now auto-update. This is a little bit experimental, but it should hopefully facilitate an easier time with updating. Updates can also be checked in the new Help menu (Help -> Check for Updates).

## Automatic Pathways

The app will now try and determine the location of the game data, executable, and workshop folder. Failing that, these pathways can be set manually.

## New Buttons

### Refresh

Refreshes the UI, reloading all mods, profiles, load orders, and workshop updates.

### Export

* Export Active Mods
Automatically names the zip using your load order name + current date, and saves the zip to the Export folder, where the DivinityModManager is located.

* Export Active Mods As...
Lets you choose a name/location to save the zip file.

### Shortcuts

* Open Mod Folder
* Open Steam Workshop Folder
* Open Divinity: Original Sin 2 - Definitive Edition

### Support

* Donation Link
* Github Repository Link

## New Preferences (Settings -> Preferences)

New settings have been added to the preferences window. You'll need to open the program before you see these in the setting.json file.

### General

#### Game Executable Path

The path to EoCApp.exe. For using a new shortcut button to launch the game.

#### DOS2 Workshop Path

The Steam DOS2 workshop directory. Used to check for mod updates.

#### Enable Story Log

When launching Divinity: Original Sin 2 - Definitive Edition through the shortcut, this will enable the story log.

#### Enable Automatic Updates

Enabled by default, unchecking this option will skip checking for updates when the program starts.

### Debug

#### Enable Logging

The automatic logs can now be enabled/disabled at will (defaults to off).