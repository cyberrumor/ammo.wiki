Ammo has special logic which ensures files are installed to the correct place even if a mod is packaged without file location information.

Because of this logic, ammo is capable of managing mods even if the mod explicitly states it can't be installed with a mod organizer. For example, [SSE Engine Fixes](https://www.nexusmods.com/skyrimspecialedition/mods/17230) claims the "Part 2" download must be installed manually. Although their instructions may hold true for poorly written mod organizers like Vortex, ammo is perfectly capable of contending with these mods.

This also means ammo can be used to install and manage script extenders. When managing script extenders with ammo, the basic steps are:

1. Launch the vanilla game through Steam at least once before installing a script extender.
2. Download a script extender then install, activate, and commit with ammo.
3. Set launch options in Steam listed below. These options will make Steam execute the script extender instead of the normal game launcher.
4. Launch the game through Steam via the "Play" button.

The following sections list the correct launch options.

## SKSE - Skyrim Special Edition Script Extender

```
eval $( echo "%command%" | sed 's+SkyrimSELauncher.exe+/skse64_loader.exe+g' )
```

## OBSE - Oblivion Remastered Script Extender

```
eval $( echo "%command%" | sed 's+OblivionRemastered.exe+/OblivionRemastered/Binaries/Win64/obse64_loader.exe+g' )
```