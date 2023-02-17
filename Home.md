# Welcome to the XPrism Wiki!

## Install XPrism
### Dependencies (Debian)
```sh
sudo apt install -y make gcc libx11-dev libxft-dev libxinerama-dev xorg libfreetype6-dev libfontconfig1-dev xorg-dev #XPrism essentials
sudo apt install -y compton #Compositor (OPTIONAL)
sudo apt install -y network-manager-gnome pasystray #Network Applet/Volume Applet (OPTIONAL)
sudo apt install -y dunst #Notifications (OPTIONAL)
sudo apt install -y fonts-font-awesome fonts-firacode libharfbuzz-dev #Fonts
sudo apt install -y nitrogen #Wallpaper Manager
```
### Install (Universal Script)
```sh
cd ~
git clone https://github.com/TrudeEH/XPrism
cd XPrism
./install.sh
```