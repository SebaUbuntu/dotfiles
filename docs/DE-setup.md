# DE setup

Using GNOME on EndeavourOS

## Packages

### Base

- android-tools
- htop
- jdk-openjdk
- libva-utils
- python-pipx
- vdpauinfo
- vulkan-tools

#### Intel

- intel-media-driver
- libvdpau-va-gl (+ `VDPAU_DRIVER=va_gl` in `/etc/environment`)
- vulkan-intel

#### NVIDIA

- nvidia-open
- nvidia-utils
- nvidia-settings
- libva-nvidia-driver

#### CLEVO NP50DB

- clevo-drivers-dkms-git
- tuxedo-control-center-bin

### GNOME

- decibels
- gnome-connections
- gnome-firmware
- gnome-remote-desktop
- gnome-shell-extension-appindicator
  - libappindicator
  - libappindicator-gtk2
- gnome-shell-extension-arc-menu
- gnome-shell-extension-astra-monitor-git
  - amdgpu_top
- gnome-shell-extension-dash-to-panel
- gnome-shell-extension-gtk4-desktop-icons-ng

Remove:

- uxterm
- xterm

### GUI core

Install:

- google-chrome

### Fun

- discord
- easyeffects
  - carla
  - calf
  - lsp-plugins-lv2
  - zam-plugins-lv2
  - mda.lv2
- element-desktop
- feishin
- openrgb
  - i2c-tools
- spotify
  - spotify-adblock
- telegram-desktop

### Office

- biber
- obsidian
- pandoc
- texlive
- texlive-lang

### Development

Install:

- android-studio
- android-studio-for-platform
- ccache
- fastlane
- ghidra
- gitkraken
- intellij-idea-ultimate-edition
  - intellij-idea-ultimate-edition-jre
- libc++
- lineageos-devel
- meld
- python-poetry
- python-virtualenv
- ruby-bundler
- rustrover
  - rustrover-jre
- visual-studio-code-bin
- webstorm
  - webstorm-jre

## Configuration

### GNOME Settings

- Disable active angle
- Set number of workspaces to 1

### GNOME extensions

- appindicator-support (system)
- arcmenu (system)
- dash-to-panel (system)
- freon (system)
- gtk4-desktop-icons-ng (system)

### GNOME tweaks

- Fonts > Monospace Text > Cascadia Mono Regular 10
- Mouse & Touchpad > Enable "Paste on middle click"
- Windows > Titlebar buttons > Maximize and minimize
- Set "Qogir-dark" as cursor theme
- Set "ZorinBlue-Dark" as icons and older applications theme

### Dash to Panel

- Disable "Display panels on all monitors"
- Hide "Show applications button"
- Move "Date and time" to the most right, after "Show desktop button"
- Style > App icon margin > 0
- Style > App icon padding > 8
- Style > Enable "Override panel theme background opacity"
- Style > Enable "Dynamic background opacity"

### Nautilus

- Order folders first
- Enable "Create shortcut" and "Permanently delete" actions on right click menu

### Dash icons

- Google Chrome
- Files
- Terminal
- Telegram
- Discord
- Element
- Spotify
- Feishin
- Visual Studio Code
- Obsidian
- GitKraken
- Android Studio
- Android Studio for Platform
- IntelliJ IDEA Ultimate Edition
- RustRover
- WebStorm

### desktop-icons

- Set icons size to "Small"

### GNOME text editor

- Enable "Show line numbers"
- Enable "Highlight current line"
- Enable "Show panoramic map"
- Disable "Restore session"
