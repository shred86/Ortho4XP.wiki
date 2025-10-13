Ortho4XP is a Python-based tool that relies on various dependencies. Two methods exist for setting up Ortho4XP, the [recommended setup](https://github.com/shred86/Ortho4XP/wiki/Installation#recommended-setup) which is a bundled version requiring no additional setup and the [manual setup](https://github.com/shred86/Ortho4XP/wiki/Installation#manual-setup) where dependencies must be installed separately.

# Recommended setup
## New installation
Download the version specific for your operating system and architecture. The download will contain the Ortho4XP application and a folder labeled `_internal` that contains all of the dependencies and files used by Ortho4XP. The application and `_internal` folder must be kept together. The data for Ortho4XP is located in `/_internal/Ortho4XP_Data/`.

## Updating from 1.40.07
If updating from version 1.40.07, the full version must be downloaded. Move everything in the "Ortho4XP_Data" folder except "Utils" and "Providers" (unless you have modified or custom providers) **from your previous version of Ortho4XP** to the new version of Ortho4XP.

![copy_example gif 57e118eab51f526109bf44e83be2e929](https://github.com/user-attachments/assets/2f920130-61c8-4e47-a6dc-690063cc731a)

## Updating from 1.40.08
If updating from version 1.40.08, meaning you installed the full version of Ortho4XP 1.40.08 previously (did not upgrade), only the Ortho4XP executable file needs to be updated which can be downloaded using the link below under the "Update" column.

## Download Links

### Version 1.40.09
| Operating System  | Architecture | Full Version | Update   |
| ----------------- | ------------ | ------------ | -------- |
| Windows 10/11        | x86 64-bit   | [Download](https://drive.google.com/file/d/19yrhcfkxIg8xAWYiYiMYyWGOwopVS2-n/view?usp=sharing)     | [Download](https://drive.google.com/file/d/1Xurlno6-GS-Qa930wH0TcP0tkaQKopEY/view?usp=sharing) |
| macOS 26        | ARM 64-bit   | [Download](https://drive.google.com/file/d/1s24FA_gRVxxitK4h9moptcbGDUU-h-pg/view?usp=sharing)     | [Download](https://drive.google.com/file/d/1m74q44zV1rrO9lufDoKpY6RsnwIXZuu6/view?usp=sharing) |
| Linux (Debian 13)             | x86 64-bit   | [Download](https://drive.google.com/file/d/1Q6xC2e00vXklOWGUGSbDENkqEzDCSp6R/view?usp=sharing)     | [Download](https://drive.google.com/file/d/16ydutVfEJqjVBBlwka4DRtORs0JIa8Ts/view?usp=sharing) |

Launch Ortho4XP by opening the Ortho4XP executable. A Command Prompt or Terminal window will appear which will need to remain open while the application is open. The first time Ortho4XP is opened, it can take up to 10-20 seconds before the main interface appears.

## Additional steps for macOS
Before launching Ortho4XP, macOS users will have to remove macOS security restrictions on application and its dependencies.
1. Open a Terminal window and browse to your Ortho4XP folder:
`cd /path/to/Ortho4XP`

2. Run the following which can several minutes to complete: `xattr -dr com.apple.quarantine *`

# Manual setup

For users who prefer not to use the bundled/packaged version, Ortho4XP can be set up manually by first [clicking here to download](https://github.com/shred86/Ortho4XP/archive/refs/heads/master.zip) this repository, extract it to a preferred location on your computer and follow the instructions for your operation system below.

## Windows

1. Download and install [Python 3.13.5](https://www.python.org/downloads/). Use the "Customize installation" option and make sure "pip" and "tcl/tk and IDLE" are selected on the Optional Features page and "Add python to environmental variables" is selected on the following page.

2. Run the installation script by opening `install_windows.bat`

3. Launch Ortho4XP using `start_windows.bat`

## Linux

Steps will vary depending on your Linux distribution and version.

For Arch Linux based distributions, install `p7zip`, `tk` and `gdal` with pacman. When installing python requirements, install everything listed in requirements.txt with the one exception that the version of gdal must match the version installed with `pacman`.

For Debian based distributions, you will need the following packages for setting up using Python 3.13:
* python3.13
* python3.13-venv
* python3.13-tk
* python3.13-dev
* build-essential
* libgdal-dev

As mentioned above with Arch Linux, install everything listed in requirements.txt with the one exception that the version of gdal must match the version installed with `apt`.

## macOS

1. Open Terminal and navigate to the Ortho4XP directory. A simple way to do this is hold the Control key and mouse click (or just "right click") the Ortho4XP folder, select "Services" -> "New Terminal at Folder". The additional steps are Terminal commands.

2. Install the [Homebrew package manager](https://brew.sh):
```/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"```

3. Update the install_mac.sh permissions to allow it to be executed:
```chmod 755 install_mac.sh```

4. Run the installation script:
```./install_mac.sh```

_Note: The install process can take 30+ minutes depending on your system._

5. Start Ortho4XP using:
```./start_mac.sh```