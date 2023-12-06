We'll use SSEEdit in these examples, but the process is the same for other xEdit distributions, requiring only changes to the
game folder name, wine prefix path, and executable name.

## Install script extender

```
 index | Download
-------|---------
[0]     sseedit_v415.7z

 index | Activated | Mod name
-------|-----------|------------

 index | Activated | Plugin name
-------|-----------|------------

Skyrim Special Edition >_: install mod 0
```
Commit changes:
```
Skyrim Special Edition >_: commit
```
## Make a script for it
In `/usr/local/bin/sseedit`:
```
#!/bin/bash
WINEPREFIX=$HOME/.steam/steam/steamapps/compatdata/489830/pfx wine $HOME/.steam/steam/steamapps/common/Skyrim\ Special\ Edition/SSEEdit.exe -I:$HOME/.steam/steam/steamapps/compatdata/489830/pfx/drive_c/users/steamuser/Documents/My\ Games/Skyrim\ Special\ Edition/Skyrim.ini
```
Then run `sudo chmod +x /usr/local/bin/sseedit`

## Launch
From terminal, you can now launch sseedit with `sseedit`.