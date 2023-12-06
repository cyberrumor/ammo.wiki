# Dependencies
- `com.valvesoftware.Steam` from Flatpak or `steam` from your distro official repos
- `python` 3.10 or later
- `p7z` (or something else that puts `7z` in your PATH).
- A supported game is installed through Steam
- `git` is required for downloading and updating.


# Installation
### Steam Deck
Steam deck users with a read-only rootfs (default) will need to install pip for their user
so they can pull down build dependencies and install ammo. Don't run this as root.
```bash
python -m ensurepip --upgrade
python -m pip install --upgrade pip
```
If you have a read/write rootfs and have installed pip system-wide through pacman, keep in mind
that updating your steam deck will revert any changes to the overlay fs, so using the per-user
installation method is recommended.
### Everyone
This includes steam deck users, once they have pip.
```bash
# Add user-local bin directory to PATH for future terminal sessions.
# If you use something like zsh instead of bash, use ~/.zshrc instead.
echo 'PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
# Immediately update PATH for the current terminal so you don't have to restart it
PATH="$HOME/.local/bin:$PATH"
# Make a directory for your cloned repos to live, if you don't already have one.
# Change directories into it.
mkdir -p ~/git && cd ~/git
# Download ammo
git clone https://github.com/cyberrumor/ammo
# change directory to the freshly downloaded ammo repo
cd ammo
# Install the build dependencies with pip. Newer versions of python won't allow you to do that
# without passing --break-system-packages, so add that flag if it fails without.
pip3 install -r requirements.txt || pip3 install --break-system-packages -r requirements.txt
# Install the pip package in the current directory (in this case, ammo).
pip3 install . || pip3 install --break-system-packages .
```
You can now execute ammo with the terminal command `ammo`.


# Updating
```bash
# This will be `cd ~/git/ammo` if you followed the example above
cd /path/to/ammo/clone/dir
# Update ammo with git
git pull
# Use pip to reinstall the package in the current directory (in this case, ammo).
pip3 install --force-reinstall . || pip3 install --break-system-packages --force-reinstall .
```
