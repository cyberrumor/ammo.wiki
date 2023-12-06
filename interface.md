
In ammo, you can issue the `help` command, which will show a menu of the current commands available to you.
This menu is shown in [docopt](http://docopt.org/) format, which is worth learning if you're new to CLI programs.

The main interface includes 3 lists. At the top, we have our list of downloads. The middle contains our list of
mods. The last list contains our plugins.

The numbers on the left of list items indicate their index which is used to select components. The index of mods
and plugins represent load order. Higher numbers win file conflicts.

The "prompt" is the text shown before the input field, and will generally contain the name of the game:
```
Skyrim Special Edition >_:
```
If you have unsaved changes, the prompt will contain an asterisk instead of an underscore:
```
Skyrim Special Edition >*:
```
When you have unsaved changes, you can save them with the `commit` command:
```
Skyrim Special Edition >*: commit
```

Note that some commands require an absence of unsaved changes to execute. These commands require an absence of unsaved changes to execute
because they need to `commit` after execution. Those commands do this automatically, and attempting to execute a command that requires
an absence of unsaved changes will not hurt anything (you will just be presented with a prompt asking you to run `commit`).
