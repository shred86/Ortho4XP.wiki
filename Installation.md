[Download](https://github.com/shred86/Ortho4XP/archive/refs/heads/dev.zip) this repository and extract it to a preferred location on your computer and follow the instructions for your operation system below.

# Windows

**.bat scripts are currently being worked on so these steps will not work.**

1. Download and install [Python 3.12.3](https://www.python.org/downloads/release/python-3123/). Use the "Customize installation" option and make sure "pip" and "tcl/tk and IDLE" are selected on the Optional Features page and "Add python to environmental variables" is selected on the following page.

2. Run the installation script by opening `install_win.bat`

3. Launch Ortho4XP using `start_win.bat`

# Linux

Not yet updated.

# macOS

1. Open Terminal and navigate to the Ortho4XP directory. A simple way to do this is hold the Control key and mouse click (or just "right click") the Ortho4XP folder, select "Services" -> "New Terminal at Folder". The additional steps are Terminal commands.

2. Install Command Line Tools (CLT) for Xcode: ```xcode-select --install```

2. Install the [Homebrew package manager](https://brew.sh):
```/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"```

3. Update the install_mac.sh permissions to allow it to be executed:
```chmod 755 install_mac.sh```

4. Run the installation script:
```./install_mac.sh```

_Note: The install process can take 30+ minutes depending on your system._