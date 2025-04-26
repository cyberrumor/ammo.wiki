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