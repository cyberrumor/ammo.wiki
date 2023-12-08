## Installing with ammo

Ammo finds archives from your ~/Downloads folders, and displays them in the topmost list. This means you can simply use your
web browser to download mods. On the Nexus, you would use the "Manual Download" button, not the "Mod Manager Download" button.
If prompted, save mods to ~/Downloads.

If ammo looks like this:
```
 index | Download
-------|---------
[0]     sseedit_v415.7z
[1]     address_library.zip
[2]     skse64_2_02_04.7z
[3]     standard_lighting_templates.7z

 index | Activated | Mod name
-------|-----------|------------

 index | Activated | Plugin name
-------|-----------|------------

Skyrim Special Edition >_:
```
it means we had archives in our ~/Downloads folder. We can install them one by one by selecting their index with the install command.

Install sseedit_v415.7z:
```
Skyrim Special Edition >_: install 0
```

Install skse64_2_02_04.7z:
```
Skyrim Special Edition >_: install 2
```

Or we can install all of our downloads with the 'all' keyword:
```
Skyrim Special Edition >_: install all
```

As mods are installed, they will be extracted to the directory `$HOME/.local/share/ammo/Skyrim\ Special\ Edition/mods`.
Installing mods will also cause them to appear in ammo's second list, the mods list:
```
 index | Activated | Mod name
-------|-----------|------------
[0]     [False]     sseedit_v415
[1]     [False]     address_library
[2]     [False]     skse64_2_02_04
[3]     [False]     standard_lighting_templates
```

## Installing manually for use with ammo
If you need to manually make ammo aware of a mod (for example, if 7z can't extract the archive but you've extracted it with another tool
and now have an unmanaged mod folder), you can simply copy your mod's folder to `$HOME/.local/share/ammo/Skyrim\ Special\ Edition/mods`, then run
```
Skyrim Special Edition >_: refresh
```