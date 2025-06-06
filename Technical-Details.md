# Project Vision

Ammo loosely follows the model/view/controller pattern, though the model is
represented as class attributes of the controller.
On startup, ammo scans the game directory and mod directory to discover
which mods are configured. It reads the game's `plugins.txt` to discover plugin
load order, and `~/.local/share/ammo/<game>/ammo.conf` to discover mod load order.
This data is populated into attributes for a class known as a controller. Those
attributes represent the model, and the methods of the controller manipulate it.

A controller is nested within a wrapper class responsible for the view. The view
class parses public methods of the controller as well as things like type hints
and doc strings to pragmatically generate a help menu and expose those methods to
users as interactive CLI commands.

When these commands are executed, the state of the controller's attributes change.
This could be something like changing the mod load order, deactivating a plugin,
etc. These changes are in-memory and do not persist until a user executes a command
dedicated to persisting that temporary state (historically `commit`) into storage.

This persistence is achieved through writing `ammo.conf`, `plugins.txt`, and creating
symlinks in the game directory that point to the mod files.

This separation of responsibilities allows the view class to be recycled for any
sort of interactive CLI that is necessary to expose, and has the minimum viable
amount of abstraction. It allows an interface session for a controller to be
nested within the interface session of another controller. It also allows
easily testing the controller without requiring cumbersome stdin/stdout tests.

Ammo installs mods as symlinks because they're fast to manipulate and they
provide advantages over using a database. In the case of ammo, the database
is essentially just the symlinks, which is the same resource used by the game.
Consequentially, there is minimal opportunity for the state to descynchronize
from reality.

Symlinks also have an advantage over virtual filesystems. Since a symlink is
transparent to typical consumers like games or tools, utilizing symlinks instead
of a virtual filesystem means ammo doesn't need to be responsible for launching
modding tools. Tools like xedit, LOOT, or dyndolod don't need special handling
(like exposing a virtual filesystem to them) in order for them to function.

Ammo is simple because it has a narrow scope: manage mods and plugins via CLI
using standard imports only.

Ammo is not a download manager or a game launcher, and does not integrate with
external tools. Rather, external tools are able to be used in conjunction with
ammo without requiring that integration. Tools like LOOT can simply run in-place.
Tools like xedit can simply set their output folder to
`~/.local/share/ammo/<game>/mods/overwrite`.


# Contributing

To contribute to ammo, fork the repository, clone your fork, make changes on that local repo,
then open a PR to my main branch. Ammo uses pre-commit hooks and automated tests which require
extra setup to perform locally.

## Pre-Commit Hooks

Before making your first commit, you need to ensure the `ruff` linter/formatter is
installed and available in your PATH, as well as the `pre-commit` executable. Both
of these should be available from your official repositories.

Then, run this command once from the base directory of the ammo repo to enable the pre-commit hooks:

```sh
pre-commit install
```

## Testing

The tests are designed to be run from a local .venv instead of from the ammo instance installed with pipx.
The basic steps are to create and activate a python virtual environment, install requirements, then install ammo.
Use pytest to execute tests.

E.g.,
```
# navigate to cloned ammo repository
cd /path/to/ammo

# Create a virtual environment. You only need to do this once, or when
# changing python versions, or if you deleted your .venv folder.
# `virtualenv -p <PYTHON_VERSION> .venv`
# Use the PYTHON_VERSION that the README lists as the minimum required.
# This command might look like:
virtualenv -p 312 .venv

# Activate the venv. You'll need to do this for every new terminal session.
. .venv/bin/activate

# Install requirements. This is basically just going to be setuptools so we can
# build packages locally, and pytest so we get a pytest instance that lives
# inside the venv. This part is important because calling pytest external from
# the venv when a venv is active produces very unexpected behavior.
pip3 install -r requirements.txt

# Install ammo itself. This only works from the base directory of the repository.
# You'll repeat this step between every code change.
pip3 install . --force-reinstall

# Run the tests. If they're behaving unexpectedly, double check that you remembered
# to reinstall ammo first!
pytest tests/
```

## Troubleshooting

It may be useful in your iterations to automate UI input before you've written
tests. I find the easiest way to do this is with this sort of strategy:

```sh
./ammo-test-shell --beth << END
install 0
activate_mod 0
activate_plugin 0
END
```

If you need to recreate a complex set of initial steps then supply manual input,
you can use input redirection:

```sh
(echo "instruction1"; echo "instruction2"; cat <&0) | ./ammo-test-shell --beth
```