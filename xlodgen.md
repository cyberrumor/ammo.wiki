We will use sselodgen for these examples, but the process is the same for other xlodgen distributions, requiring changes only to the
game name, game ini file, wine prefix path, and executable name.

## Get xlodgen
For sselodgen, you can get from the nexus [here](https://www.nexusmods.com/skyrimspecialedition/mods/6642)

## Install

```
 index | Download
-------|---------
[0]    sselodgen.7z

 index | Activated | Mod name
-------|-----------|------------
[0]     [True]      sseedit_v415

 index | Activated | Plugin name
-------|-----------|------------

Skyrim Special Edition >_: install 0
```

## Activate
```
 index | Activated | Mod name
-------|-----------|------------
[0]     [True]      sseedit_v415
[1]     [False]     sselodgen

 index | Activated | Plugin name
-------|-----------|------------

Skyrim Special Edition >_: activate mod 1
```

## Commit changes
```
Skyrim Special Edition >*: commit
```

## Make a script for xlodgen
In `/usr/local/bin/sselodgen`:
```
#!/bin/bash

# Create a mod folder called "overwrite"
mkdir -p $HOME/.local/share/ammo/Skyrim\ Special\ Edition/mods/overwrite

# Launch sselodgen set to output to the "overwrite" mod
WINEPREFIX=$HOME/.steam/steam/steamapps/compatdata/489830/pfx wine $HOME/.steam/steam/steamapps/common/Skyrim\ Special\ Edition/SSELODGen.exe -sse -o:"$HOME/.local/share/ammo/Skyrim Special Edition/mods/overwrite" -I:$HOME/.steam/steam/steamapps/compatdata/489830/pfx/drive_c/users/steamuser/Documents/My\ Games/Skyrim\ Special\ Edition/Skyrim.ini

# If the "overwrite" mod is an empty folder, delete it.
rmdir --ignore-fail-on-non-empty ~/.local/share/ammo/Skyrim\ Special\ Edition/mods/overwrite
```
Make sure the script is executable!
`sudo chmod +x /usr/local/bin/sselodgen`

## Run sselodgen
Launch sselodgen from terminal with `sselodgen`. Configure and run the tool, and close the window when it completes.

## Refresh
If you restart ammo or simply run
```
Skyrim Special Edition >_: refresh
```

## Rename
you should now have a mod called `overwrite`. Rename that mod to something useful like sselodgen_output:
```

 index | Activated | Mod name
-------|-----------|------------
[0]     [True]      sseedit_v415
[1]     [True]      sselodgen
[2]     [False]     overwrite

 index | Activated | Plugin name
-------|-----------|------------

Skyrim Special Edition >_: rename mod 2 sselodgen_output
```

## Activate
Now you can activate it:
```
 index | Activated | Mod name
-------|-----------|------------
[0]     [True]      sseedit_v415
[1]     [True]      sselodgen
[2]     [False]     sselodgen_output

 index | Activated | Plugin name
-------|-----------|------------

Skyrim Special Edition >_: activate mod 2
```

## Commit changes
```
Skyrim Special Edition >_: commit
```