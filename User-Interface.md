## Main window
![Main Screen](https://github.com/shred86/Ortho4XP/assets/32663154/b4dda651-9ae7-48af-a13d-b9e91188e001)

The main window is what the user is presented when Ortho4XP is launched. 

* **Latitude”/”Longitude** - Coordinates of the currently selected/active tile which is referenced by its southwestern most corner.
* **Imagery** – Image source used for building tiles.
* **Zoomlevel** – Zoom level of images used for building tiles.
* **Base Folder** – Location where the tiles will be saved. If the field is left empty, tiles will be saved in the Tiles folder in the base Ortho4XP directory.
* **Ortho4XP Config (tool icon)** – Opens the Ortho4XP Config window.
* **Preview / Custom zoomlevels (magnifying glass icon)** – Opens the Preview / Custom zoomlevels window.
* **Tiles collection and management (earth icon)** – Opens the “Tiles collection and management window”
* **Stop (hand icon)** – Stops/aborts the build process.
* **Close (power button icon)** – Closes Ortho4XP (recommended way to close the application to prevent issues such as corrupt images).
* **Assemble Vector data** -  First step in Ortho4XP tile build process for the selected/active tile.
* **Triangulate 3D mesh** – Second step in Ortho4XP tile build process for the selected/active tile.
* **Draw Water Masks** – Third step in the Ortho4XP tile build process for the selected/active tile.
* **Build Imagery/DSF** – Final step in the Ortho4XP tile build process that builds imagery (.dds format) and tile (.dsf format) that X-Plane uses. This will create the individual tile folders (e.g. “zOrtho4XP_+47-123”) within the base folder you specified. 

The three gray rectangles below the build options provide a progress bar for the build process. The blank white area is where text output is provided for the build process.

## Ortho4XP Config window
![Ortho4XP Config](https://github.com/shred86/Ortho4XP/assets/32663154/78919213-8176-4742-b85e-97fa0cd6ccef)

The Ortho4XP Config window is where you can set configuration options globally and for each individual tile.

Ortho4XP has default global configuration settings it will use but these can be modified in this window. If a setting is modified, select "Write App Cfg" to save these changes which will be stored in a global configuration file called "Ortho4XP.cfg", located in the base Ortho4XP directory. These global configuration settings are automatically loaded when Ortho4XP is launched.

Each tile also has its own configuration file (e.g. Ortho4XP_+36-115.cfg) located in its respective tile folder (e.g. zOrtho4XP_+36-115). These configuration files are based on the global configuration when they're first created. They are created when either the "Write Tile Cfg" button is selected in the Ortho4XP Config window or "Build Imagery/DSF" button is selected (building the tile). If the configuration already exists, it will be overridden. The tile configuration files not only contain settings that appear in the Ortho4XP config window but are also where zones are saved when customizing the imagery zoom level for an individual tile. These individual tile configurations are not loaded when a tile is selected and must be loaded manually using the “Load Tile Cfg” button and then clicking “Apply”.

## Tiles collection and management window
![Tiles collection and management](https://github.com/shred86/Ortho4XP/assets/32663154/2c83cd8f-13ff-4d72-99f3-958551662c0b)


## Preview custom zoomlevels window
![Preview custom zoomlevels](https://github.com/shred86/Ortho4XP/assets/32663154/ba896024-3795-4ade-a478-6c462d7e8195)
