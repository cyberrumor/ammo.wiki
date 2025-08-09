# Special-Case Mods

This page describes how to use ammo with mods which require manual intervention before they will function.

## Script Extenders

This section describes how to use Script Extenders with Ammo, and provides context on why ammo solves the problems presented by Script Extenders the way that it does.

### Compatibility

Ammo has special logic which ensures mod files are installed to the correct locations even if that mod is packaged without file location information (which is often the case for mods which provide .dll files, like Script Extenders).

Because of this logic, ammo is capable of managing mods even if the mod explicitly states it can't be installed with a mod manager, like the "Part 2" download from [SSE Engine Fixes](https://www.nexusmods.com/skyrimspecialedition/mods/17230); or any Script Extender.

### Separation of Concerns

Self respecting mod managers like ammo aren't responsible for launching games. Mod managers which do so violate _concern separation_. Mod managers should be responsible for managing mods, and game launchers should be responsible for launching games.

Since Script Extenders expect to be treated as the game's main executable, overreaching mod managers have taken the approach of launching the game themselves.

The correct way to solve this problem is to configure the game launcher to execute the Script Extender (instead of launching the game through the mod manager).

### How to Use Script Extenders

To install Script Extenders with ammo:
- launch the vanilla game through Steam at least once first.
- Download the Script Extender then install, activate, and commit with ammo.

Then, configure Steam to launch the Script Extender via setting the launch options below.

### Launch Options

#### SKSE - Skyrim Special Edition Script Extender

```
eval $( echo "%command%" | sed 's+SkyrimSELauncher.exe+/skse64_loader.exe+g' )
```

#### OBSE - Oblivion Remastered Script Extender

```
eval $( echo "%command%" | sed 's+OblivionRemastered.exe+/OblivionRemastered/Binaries/Win64/obse64_loader.exe+g' )
```

## Community Shaders

This section describes how to get [Community Shaders](https://www.nexusmods.com/skyrimspecialedition/mods/86492) working for Skyrim Special Edition on Linux.

- Follow the [instructions above](https://github.com/cyberrumor/ammo/wiki/Special%E2%80%90Case-Mods#script-extenders) for Script Extenders.
- Install pipx via your package manager.
- Install protontricks via pipx: `pipx install protontricks`.
- Install d3dcompiler_47.dll via protontricks: `protontricks 489830 d3dcompiler_47`.
- Download [vc_redist.x64.exe](https://aka.ms/vs/17/release/vc_redist.x64.exe).
- Execute vc_redist.x64.exe with `protontricks-launch --appid 489830 ~/Downloads/VC_redist.x64.exe`.
- Install Community Shaders and all the dependencies listed on the nexus via a mod manager (like ammo).
- Launch the game through Steam.

# Ammo's Tool Manager

From ammo, type in `tools` to enter the tools manager. This works much the same as the mod manager, but tools will be installed outside of your game folder (which is a behavior that some tools, like DynDOLOD, require). Tools are associated with specific games, so if you're managing multiple games that require the same tool, that tool will need to be installed and configured once per game.

# Prerequisites
- Install protontricks via `pipx install protontricks`. Using it instead of wine ensures your tools run in the same environment as the game.

# External Tools

This page explains how to use ammo with external modding tools like DynDOLOD or xEdit, and provides example scripts to launch those tools.

If you're happy to launch these tools via terminal, then the scripts below should be of use to you. If you prefer to launch your scripts via GUI, you will need to also create appropriate `.desktop` files in `~/.local/share/application/` which launch these scripts. Creating these .desktop files is outside the scope of this document.

## SSEEdit
- Install SSEEdit with ammo then rename the tool to `sseedit`. 
- Create `/usr/local/bin/sseedit` with the following contents:
```
#!/bin/bash

# Create a mod folder called "overwrite"
mkdir -p $HOME/.local/share/ammo/Skyrim\ Special\ Edition/mods/overwrite

# Launch sseedit set to output to the "overwrite" mod
protontricks-launch --appid 489830 $HOME/.local/share/ammo/Skyrim\ Special\ Edition/tools/sseedit/SSEEdit.exe -sse -o:$HOME/.local/share/ammo/Skyrim\ Special\ Edition/mods/overwrite -I:$HOME/.steam/steam/steamapps/compatdata/489830/pfx/drive_c/users/steamuser/Documents/My\ Games/Skyrim\ Special\ Edition/Skyrim.ini -p:$HOME/.steam/steam/steamapps/compatdata/489830/pfx/drive_c/users/steamuser/AppData/Local/Skyrim\ Special\ Edition/Plugins.txt

# If the "overwrite" mod is an empty folder, delete it.
rmdir --ignore-fail-on-non-empty ~/.local/share/ammo/Skyrim\ Special\ Edition/mods/overwrite
```
- Make it executable with `sudo chmod +x /usr/local/bin/sseedit`.
- You can now launch `sseedit` from a bash shell.
- For QuickAutoClean, create a file `/usr/local/bin/quickautoclean` with the following contents:
```
#!/bin/bash

# Create a mod folder called "overwrite"
mkdir -p $HOME/.local/share/ammo/Skyrim\ Special\ Edition/mods/overwrite

# Launch sseedit set to output to the "overwrite" mod
protontricks-launch --appid 489830 $HOME/.local/share/ammo/Skyrim\ Special\ Edition/tools/sseedit/SSEEditQuickAutoClean.exe -sse -o:$HOME/.local/share/ammo/Skyrim\ Special\ Edition/mods/overwrite -I:$HOME/.steam/steam/steamapps/compatdata/489830/pfx/drive_c/users/steamuser/Documents/My\ Games/Skyrim\ Special\ Edition/Skyrim.ini -p:$HOME/.steam/steam/steamapps/compatdata/489830/pfx/drive_c/users/steamuser/AppData/Local/Skyrim\ Special\ Edition/Plugins.txt

# If the "overwrite" mod is an empty folder, delete it.
rmdir --ignore-fail-on-non-empty ~/.local/share/ammo/Skyrim\ Special\ Edition/mods/overwrite
```
- Make it executable with `sudo chmod +x /usr/local/bin/quickautoclean`.
- You can now launch `quickautoclean` from a bash shell.

## SSELODGen
- Install SSELODGen with ammo then rename the tool to `sselodgen`. Then create `/usr/local/bin/sselodgen` with the following contents:
```
#!/bin/bash

# Create a mod folder called "lodgen_output"
mkdir -p $HOME/.local/share/ammo/Skyrim\ Special\ Edition/mods/lodgen_output

# Launch sselodgen set to output to the "lodgen_output" mod
protontricks-launch --appid 489830 $HOME/.local/share/ammo/Skyrim\ Special\ Edition/tools/sselodgen/SSELODGen.exe -sse -o:$HOME/.local/share/ammo/Skyrim\ Special\ Edition/mods/lodgen_output -I:$HOME/.steam/steam/steamapps/compatdata/489830/pfx/drive_c/users/steamuser/Documents/My\ Games/Skyrim\ Special\ Edition/Skyrim.ini -p:$HOME/.steam/steam/steamapps/compatdata/489830/pfx/drive_c/users/steamuser/AppData/Local/Skyrim\ Special\ Edition/Plugins.txt

# If the "lodgen_output" mod is an empty folder, delete it.
rmdir --ignore-fail-on-non-empty ~/.local/share/ammo/Skyrim\ Special\ Edition/mods/lodgen_output
```
- Make it executable with `sudo chmod +x /usr/local/bin/sselodgen`.
- Launch `sselodgen` from a bash shell.
- If you get errors about not being able to create a file, manually `mkdir` the path leading up to that file within your game's wine prefix.

## Nifskope
- Install Nifskope with ammo then rename the tool to `nifskope`.
- Create a file `/usr/local/bin/nifskope` with the following contents:
```
#!/bin/bash
protontricks-launch --appid 489830 $HOME/.local/share/ammo/Skyrim\ Special\ Edition/tools/nifskope/NifSkope.exe
```
- Make it executable with `sudo chmod +x /usr/local/bin/nifskope`.
- Launch `nifskope` from a bash shell.

## TexGen
- Create a file `/usr/local/bin/texgen` with the following contents:
```
#!/bin/bash

# Create a mod folder called "texgen_output"
mkdir -p $HOME/.local/share/ammo/Skyrim\ Special\ Edition/mods/texgen_output

# Launch texgen set to output to the "overwrite" mod
protontricks-launch --appid 489830 $HOME/.local/share/ammo/Skyrim\ Special\ Edition/tools/dyndolod/TexGenx64.exe -SSE -o:$HOME/.local/share/ammo/Skyrim\ Special\ Edition/mods/texgen_output -I:$HOME/.steam/steam/steamapps/compatdata/489830/pfx/drive_c/users/steamuser/Documents/My\ Games/Skyrim\ Special\ Edition/Skyrim.ini -p:$HOME/.steam/steam/steamapps/compatdata/489830/pfx/drive_c/users/steamuser/AppData/Local/Skyrim\ Special\ Edition/Plugins.txt

# If the "texgen_output" mod is an empty folder, delete it.
rmdir --ignore-fail-on-non-empty ~/.local/share/ammo/Skyrim\ Special\ Edition/mods/texgen_output
```
- Make it executable with `sudo chmod +x /usr/local/bin/texgen`.
- Launch `texgen` from a bash shell.
- When you run TexGen, make sure you select DXT5 as the compression algorithm or DynDOLOD will crash with "A call to an OS function failed"
- See [https://stepmodifications.org/forum/topic/19354-linuxproton-a-call-to-an-os-function-failed/#comment-277538](https://stepmodifications.org/forum/topic/19354-linuxproton-a-call-to-an-os-function-failed/#comment-277538)

## DynDOLOD
- Install DynDOLOD with ammo then rename the tool to `dyndolod`.
- Create a file `/usr/local/bin/dyndolod` with the following contents:
```
#!/bin/bash

# Create a mod folder called "dyndolod_output"
mkdir -p $HOME/.local/share/ammo/Skyrim\ Special\ Edition/mods/dyndolod_output

# Launch dyndolod set to output to the "dyndolod_output" mod
protontricks-launch --appid 489830 $HOME/.local/share/ammo/Skyrim\ Special\ Edition/tools/dyndolod/DynDOLOD/DynDOLODx64.exe -SSE -o:$HOME/.local/share/ammo/Skyrim\ Special\ Edition/mods/dyndolod_output -I:$HOME/.steam/steam/steamapps/compatdata/489830/pfx/drive_c/users/steamuser/Documents/My\ Games/Skyrim\ Special\ Edition/Skyrim.ini -d:$HOME/.steam/steam/steamapps/common/Skyrim\ Special\ Edition/Data -m:$HOME/.steam/steam/steamapps/compatdata/489830/pfx/drive_c/users/steamuser/My\ Documents/My\ Games/Skyrim\ Special\ Edition -p:$HOME/.steam/steam/steamapps/compatdata/489830/pfx/drive_c/users/steamuser/AppData/Local/Skyrim\ Special\ Edition/Plugins.txt

# If the "dyndolod_output" mod is an empty folder, delete it.
rmdir --ignore-fail-on-non-empty ~/.local/share/ammo/Skyrim\ Special\ Edition/mods/dyndolod_output
```
- Make it executable with `sudo chmod +x /usr/local/bin/dyndolod`.
- You can now launch `dyndolod` from a bash shell.
- DynDOLOD requires proton version 10 or greater or it will error when trying to call texgen and/or lodgen.
- DynDOLOD crashes unless you use dxt5 compression when you run texgen.
- DynDOLOD requires that the Linux host has dotnet and dotnet framework installed. Get these from your package manager.
