We'll use SSEEdit in these examples, but the process is the same for other xEdit distributions, requiring only changes to the
game folder name, wine prefix path, and executable name.

## Install xEdit

```
 index | Download
-------|---------
[0]     sseedit_v415.7z

 index | Activated | Mod name
-------|-----------|------------

 index | Activated | Plugin name
-------|-----------|------------

Skyrim Special Edition >_: install 0
```
Commit changes:
```
Skyrim Special Edition >_: commit
```
## Make a script for it
In `/usr/local/bin/sseedit`:
```
#!/bin/bash

# Create a mod folder called "overwrite"
mkdir -p $HOME/.local/share/ammo/Skyrim\ Special\ Edition/mods/overwrite

# Launch sseedit set to output to the "overwrite" mod
WINEPREFIX=$HOME/.steam/steam/steamapps/compatdata/489830/pfx wine $HOME/.steam/steam/steamapps/common/Skyrim\ Special\ Edition/SSEEdit.exe -sse -o:$HOME/.local/share/ammo/Skyrim\ Special\ Edition/mods/overwrite -I:$HOME/.steam/steam/steamapps/compatdata/489830/pfx/drive_c/users/steamuser/Documents/My\ Games/Skyrim\ Special\ Edition/Skyrim.ini

# If the "overwrite" mod is an empty folder, delete it.
rmdir --ignore-fail-on-non-empty ~/.local/share/ammo/Skyrim\ Special\ Edition/mods/overwrite
```
Then run `sudo chmod +x /usr/local/bin/sseedit`

## Run xEdit
From terminal, you can now launch sseedit with `sseedit`.

Note that if the output is a plugin, this plugin might have ended up in your game's folder instead of your overwrite folder
due to a bug with xedit. Just move the plugin from your game's folder into the overwrite folder if so. You may have to create
the overwrite folder manually: `mkdir -p ~/.local/share/ammo/Skyrim\ Special\ Edition/mods/overwrite`

## Refresh
Restart ammo or run
```
Skyrim Special Edition >_: refresh
```

## Rename
```
 index | Activated | Mod name
-------|-----------|------------
[0]     [True]      sseedit_v415
[1]     [True]      sselodgen
[2]     [False]     overwrite

 index | Activated | Plugin name
-------|-----------|------------

Skyrim Special Edition >_: rename mod 2 sseedit_output
```

## Activate
Now you can activate it.
```
 index | Activated | Mod name
-------|-----------|------------
[0]     [True]      sseedit_v415
[1]     [True]      sselodgen
[2]     [False]     sseedit_output

 index | Activated | Plugin name
-------|-----------|------------

Skyrim Special Edition >_: activate mod 2
```

## Commit changes
```
Skyrim Special Edition >*: commit
```
