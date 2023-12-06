Fomods are mods that have an installation wizard, and generally require the wizard to be run before the mod can be activated.
We'll use realistic_water_2 as an example. If you try to activate a fomod and it hasn't been configured yet, you'll see an error like this:
```
 index | Activated | Mod name
-------|-----------|------------
[0]     [True]      skse64_2_02_04
[1]     [True]      address_library
[2]     [True]      standard_lighting_templates
[3]     [True]      sseedit_v415
[4]     [False]     relighting_skyrim_se

 index | Activated | Plugin name
-------|-----------|------------
[0]     [True]      StandardLightingTemplates.esp

Skyrim Special Edition >_: activate mod 4

Fomods must be configured before they can be enabled.
[Enter]
```
To configure a fomod, run the `configure <index>` command:
```
 index | Activated | Mod name
-------|-----------|------------
[0]     [True]      skse64_2_02_04
[1]     [True]      address_library
[2]     [True]      standard_lighting_templates
[3]     [True]      sseedit_v415
[4]     [False]     relighting_skyrim_se

 index | Activated | Plugin name
-------|-----------|------------
[0]     [True]      StandardLightingTemplates.esp

Skyrim Special Edition >_: configure 4
```
This will present you with a fomod install wizard. Here, you can enter numbers to toggle options:
```
Relighting Skyrim SE
--------------------------------
Page 1 / 2: Choose with or without USSEP requirement
--------------------------------

With USSEP (Recommended)
--------------------------------
This option installs a version of Relighting Skyrim that requires the
"Unofficial Skyrim Special Edition Patch" mod.

 index | Activated | Option Name
-------|-----------|------------
[0]     [True]      With USSEP (Recommended)
[1]     [False]     Without USSEP


selectexactlyone >_: 1
```
When you're happy with your selections on the current page, you can issue `n` to proceed to the next page:
```
Relighting Skyrim SE
--------------------------------
Page 1 / 2: Choose with or without USSEP requirement
--------------------------------

Without USSEP
--------------------------------
This option installs a version of Relighting Skyrim SE without the
"Unofficial Skyrim Special Edition Patch" requirement.  See Nexus
description about the use of this option!

 index | Activated | Option Name
-------|-----------|------------
[0]     [False]     With USSEP (Recommended)
[1]     [True]      Without USSEP


selectexactlyone >_: n
```
If you need to go back to the previous page, you can use the `b` command:
```
Relighting Skyrim SE
--------------------------------
Page 2 / 2: Choose a version to install
--------------------------------

Full Version
--------------------------------
This options installs the full version of Relighting Skyrim, which
includes both exterior and interior locations.

 index | Activated | Option Name
-------|-----------|------------
[0]     [True]      Full Version
[1]     [False]     Exteriors-Only Version
[2]     [False]     Interiors-Only Version


selectexactlyone >_: b
```
Advancing past the last page of the fomod install wizard with `n` will complete configuration, and you'll finally be able to activate
your mod:
```
 index | Activated | Mod name
-------|-----------|------------
[0]     [True]      skse64_2_02_04
[1]     [True]      address_library
[2]     [True]      standard_lighting_templates
[3]     [True]      sseedit_v415
[4]     [False]     relighting_skyrim_se

 index | Activated | Plugin name
-------|-----------|------------
[0]     [True]      StandardLightingTemplates.esp

Skyrim Special Edition >_: activate mod 4
```
