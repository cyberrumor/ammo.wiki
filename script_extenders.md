Ammo has special logic which ensures files are installed to the correct place even when the mod is packaged without file location information. For example, some mods contain the folders leading up to the final file location, like "Data/my_plugin.esp". Some mods aren't, and might look like "my_plugin.esp". This is true for plugin files, .dll files, .pak files, and more.

Because of this logic, ammo is capable of correctly installing mods even if the mod explicitly states it can't be installed with a mod organizer. For example, [SSE Engine Fixes](https://www.nexusmods.com/skyrimspecialedition/mods/17230) claims the "Part 2" mod must be installed manually. Although their instructions may hold true for poorly written mod organizers like Vortex, ammo is perfectly capable of contending with these mods.

This also means ammo can be used to install and manage script extenders. When managing script extenders with Ammo, the basic steps are:

1. Download the script extender, then install, activate, and commit with ammo.
2. Set the correct launch options in Steam.
3. Launch the game through Steam.

The following sections list the correct launch options.

## SKSE - Skyrim Special Edition Script Extender

```
eval $( echo "%command%" | sed 's+SkyrimSELauncher.exe+/skse64_loader.exe+g' )
```

## OBSE - Oblivion Remastered Script Extender

```
eval $( echo "%command%" | sed 's+OblivionRemastered.exe+/OblivionRemastered/Binaries/Win64/obse64_loader.exe+g' )
```