Ortho4XP is a Python-based tool that relies on various dependencies. Two methods exist for setting up Ortho4XP, the [recommended setup](https://github.com/shred86/Ortho4XP/wiki/Installation#recommended-setup) which is a bundled version requiring no additional setup and the [manual setup](https://github.com/shred86/Ortho4XP/wiki/Installation#manual-setup) where dependencies must be installed separately.

# Recommended setup
Download the version specific for your operating system and architecture. The download will contain the Ortho4XP application and a folder labeled `_internal` that contains all of the dependencies and files used by Ortho4XP. The data for Ortho4XP is located in `/_internal/Ortho4XP_Data/`.

If updating from a previous version, only the executable file is needed which can be downloaded using the link in the Update column. macOS users will have to reapply the additional steps mentioned below.

## Download Links

### Version 14.1.04 (latest)
| Operating System  | Architecture | Full Version | Update   |
| ----------------- | ------------ | ------------ | -------- |
| Windows 11        | x86 64-bit   | [Download](https://drive.google.com/file/d/1zAZW5i0JX6B9pjjotsQmzkyTka3pO48r/view?usp=share_link)     | [Download](https://drive.google.com/file/d/1NcynB5hoaQPlC6bVgPh5IgKxcbOoK54J/view?usp=share_link) |
| macOS 14.5        | ARM 64-bit   | [Download](https://drive.google.com/file/d/1gr3DQRJy65m9z9f4KXCCCPM8eCQ1a1Ii/view?usp=share_link)     | [Download](https://drive.google.com/file/d/13B9uuOq21s7bJB5GeF4Li8qNAXCkRS6Q/view?usp=share_link) |
| Linux             | x86 64-bit   | [Download](https://drive.google.com/file/d/1qQxT57Z9FgGTt5JCIRzKn3VYHjw2Y7fo/view?usp=share_link)     | [Download](https://drive.google.com/file/d/1-BIXS6RcDZxfnayXHnVqDAHTTRoKsCSo/view?usp=share_link) |

### Version 14.1.03
| Operating System  | Architecture | Full Version | Update   |
| ----------------- | ------------ | ------------ | -------- |
| Windows 11        | x86 64-bit   | [Download](https://drive.google.com/file/d/1r1OnUuDuxXEx73z4ZVF3ORVAQdUGj-Bf/view?usp=share_link)     | [Download](https://drive.google.com/file/d/1c4vW0MgjHEE2UAlZ5Kq9Qi3vX4X5ZtCi/view?usp=share_link) |
| macOS 14.5        | ARM 64-bit   | [Download](https://drive.google.com/file/d/1lDqtntItHFR_kXM-NNtHm0Nlocm2csHj/view?usp=share_link)     | [Download](https://drive.google.com/file/d/1alBZE4_s2RVT7Nerht-UYELK-zHpJwtF/view?usp=share_link) |
| Linux             | x86 64-bit   | [Download](https://drive.google.com/file/d/1XgFzhJfWrDH-6CvwFHx8VLNAy-aDFXSc/view?usp=share_link)     | [Download](https://drive.google.com/file/d/1329jveQxe0Ki9RKA4_V1q43CrKLmhWBW/view?usp=share_link) |

### Version 14.1.02
| Operating System  | Architecture | Full Version | Update   |
| ----------------- | ------------ | ------------ | -------- |
| Windows 11        | x86 64-bit   | [Download](https://drive.google.com/file/d/1GhFxDMmYudzbbiXeczVYFFvWfypMNE4K/view?usp=share_link)     | [Download](https://drive.google.com/file/d/1ZnAB8-uLwQDAO7Z_JK-cSGm6_G4ql4pC/view?usp=share_link) |
| macOS 14.5        | ARM 64-bit   | [Download](https://drive.google.com/file/d/1L6eziCTYrjHDnNLhuUAtMwHG4LZyHvXt/view?usp=share_link)     | [Download](https://drive.google.com/file/d/1sA2n2r0B_qY6lJbpsEedbq0MBbD217cR/view?usp=share_link) |
| Linux             | x86 64-bit   | [Download](https://drive.google.com/file/d/1zSYz98Udb41TzCISSvO8wPS1zEt_314y/view?usp=share_link)     | [Download](https://drive.google.com/file/d/1ohCa9UyNGZ8BaJ9Nt7faj3b3Yj-IET2r/view?usp=share_link) |

### Version 14.1.01
| Operating System  | Architecture | Full Version | Update   |
| ----------------- | ------------ | ------------ | -------- |
| Windows 11        | x86 64-bit   | [Download](https://drive.google.com/file/d/1ac23xar_YCkKVNoF2lgDp4YTABguhAsr/view?usp=share_link)     | [Download](https://drive.google.com/file/d/1PRQVpd3CyC4Ah5Uc0PA140RkOQ-dfd4a/view?usp=share_link) |
| macOS 14.5        | ARM 64-bit   | [Download](https://drive.google.com/file/d/1i3uTrIghylL69SJlFzWx84aaYadvoFfP/view?usp=share_link)     | [Download](https://drive.google.com/file/d/1xerBUpSolJ361q_DEz9Fk23Bp9FMXDlK/view?usp=share_link) |
| Linux             | x86 64-bit   | [Download](https://drive.google.com/file/d/1WCTOaGo7ok0GgI2G7manj_yxzO9GTOF5/view?usp=share_link)     | [Download](https://drive.google.com/file/d/1NhB8EZ9XKBthcr44ArduAn08Yo8SO5Wi/view?usp=share_link) |

Launch Ortho4XP by opening the Ortho4XP executable. A Command Prompt or Terminal window will appear which will need to remain open while the application is open. The first time Ortho4XP is opened, it can take up to 10-20 seconds before the main interface appears.

## Additional steps for macOS
Before launching Ortho4XP, macOS users will have to remove macOS security restrictions on application and its dependencies.
1. Open a Terminal window and browse to your Ortho4XP folder:
`cd /path/to/Ortho4XP`

1. Run the following which can several minutes to complete: `xattr -dr com.apple.quarantine *`

# Manual setup

For users who prefer not to use the bundled/packaged version, Ortho4XP can be set up manually by first [clicking here to download](https://github.com/shred86/Ortho4XP/archive/refs/heads/master.zip) this repository, extract it to a preferred location on your computer and follow the instructions for your operation system below.

## Windows

1. Download and install [Python 3.12.3](https://www.python.org/downloads/release/python-3123/). Use the "Customize installation" option and make sure "pip" and "tcl/tk and IDLE" are selected on the Optional Features page and "Add python to environmental variables" is selected on the following page.

2. Run the installation script by opening `install_windows.bat`

3. Launch Ortho4XP using `start_windows.bat`

## Linux

Steps will vary depending on your Linux distribution and version. For Debian based distributions, you will need the following packages for setting up using Python 3.12. Ortho4XP can also run on older versions of Python 3:
* python3.12 
* python3.12-venv (optional) 
* python3.12-tk
* python3.12-dev
* build-essential
* libgdal-dev (tested with version 3.8.4 and 3.9.0)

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