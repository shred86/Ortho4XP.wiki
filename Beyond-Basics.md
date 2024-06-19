There are a number of ways to use customize Ortho4XP but this section will provide some of the more common customizations. This section assumes the user has already read the [Creating Tiles](https://github.com/shred86/Ortho4XP/wiki/Creating-Tiles) page.

# Global configuration file

The global configuration file contains application settings and "global" tile settings which the tiles configuration references. The term "global" can be a bit misleading since it's only used as an initial reference to create the tiles configuration files. When creating tiles, the settings in the tile configuration file, which is editable using the Tiles Configuration tab, are the settings used for creating tiles. All of the settings can be viewed and modified in the [Ortho4XP Config window](https://github.com/shred86/Ortho4XP/wiki/User-Interface-&-Settings#ortho4xp-config-window).

# Tile configuration files

Understanding how the tile configuration files work is important to prevent issues or accidentally losing previously accomplished work.

Each tile has its own configuration file located within its own directory (e.g. "Ortho4XP_+34-112.cfg"). This configuration file contains settings specific to that tile and is also where the custom zones that were specified in the steps above are saved. It is automatically created when tiles are built, specifically during the Build Imagery/DSF step or when manually saved using the "Write Tile Cfg" button is selected in the [Ortho4XP Config window](https://github.com/shred86/Ortho4XP/wiki/User-Interface-&-Settings#ortho4xp-config-window). If the configuration already exists, then it is overridden. The default settings the tile configuration file uses comes from the global configuration file.

If modifications are made to a tile but the actual build process will be accomplished at a later time, make sure to save your work by selecting "Write Tile Cfg" in the [Ortho4XP Config window](https://github.com/shred86/Ortho4XP/wiki/User-Interface-&-Settings#ortho4xp-config-window). This is automatically performed when you build tiles during the "Build Imagery/DSF" step.

Additionally, tile configurations are automatically loaded when you start Ortho4XP or change active tiles using the [Tiles collection and management window](https://github.com/shred86/Ortho4XP/wiki/User-Interface-&-Settings#tiles-collection-and-management-window). 

_Note: This behavior is different than the original version of Ortho4XP as it does not automatically load tile configurations._

Lastly, if tiles have been customized, it's important that the tile configuration file is loaded before the tile is rebuilt (specifically, clicking the "Build Imagery/DSF" button). If rebuilding multiple tiles using the Batch build tiles feature in the [Tiles collection and management window](https://github.com/shred86/Ortho4XP/wiki/User-Interface-&-Settings#tiles-collection-and-management-window), the "Read per tile cfg" option must be selected. Otherwise, the tile configuration file will be recreated using the settings on the Tiles Configuration tab and all custom zoom levels will be lost.

# Higher zoom level orthophotos near airports

Since aircraft start off on the surface of an airport or are generally in the lower altitude structure near airports, users may prefer to have higher zoom level orthophotos. This is obviously also applicable to any area where lower altitude flying is anticipated. Ortho4XP provides the option to specify different zoom levels within a tile.

1. Set the active tile to the location of the airport of interest using the [Tiles collection and management window](https://github.com/shred86/Ortho4XP/wiki/User-Interface-&-Settings#tiles-collection-and-management-window).

2. Open the [Preview custom zoomlevels window](https://github.com/shred86/Ortho4XP/wiki/User-Interface-&-Settings#preview-custom-zoomlevels-window) which will open to the active tile selected in the previous. Click the "Preview" button in the top left of the window to load a map to find the airport of interest. Move the map around by holding the mouse button 2 (right click) and moving the mouse around.

3. Once the airport is identified, change the "Zoomlevel" under "Preview params" in the top left to "13" and click "Preview". This provides a more zoomed in view as there is currently no way to zoom in on a given map. This will reset the view to the northwest corner of the tile so move the map around to find the airport again. The "Source" under the "Preview params" can also be changed to preview different imagery providers.

_Note: Lower ZL imagery is not always representative of higher ZL imagery. Since ZL13 is the highest option for previewing, it may not reflect the actual ZL used for the tile._

4. Specify the imagery "Source" and ZL for use at the airport, hold Control and mouse click button 1 (left click) to specify an area to use higher ZL orthophoto which will be indicated by a box that matches the color of the ZL option selected. You can use different ZLs within a tile and overlapping is not an issue (the higher ZL imagery will take priority if parts of it overlap another tile). For any part of the tile that isn't set to a specific ZL, the default source and ZL set in the [Main window](https://github.com/shred86/Ortho4XP/wiki/User-Interface-&-Settings#main-window) is used. An example of ZL18 directly at and immediately surrounding the airport and ZL17 nearby the airport might look something like the screenshot below.

![custom tile ZL](https://github.com/shred86/Ortho4XP/assets/32663154/c25eed98-b05e-4144-ae4d-3c1ba691c7cf)

5. Select "Apply" and repeat the process for other airports/areas as desired. Build the tile as explained in the [Creating Tiles page](https://github.com/shred86/Ortho4XP/wiki/Creating-Tiles).

_Note: As mentioned in the Tile configuration files section above, if the tile build process will be accomplished at a later time, the "Write Tile Cfg" in the [Ortho4XP Config window](https://github.com/shred86/Ortho4XP/wiki/User-Interface-&-Settings#ortho4xp-config-window) must be selected to save any changes._

# Higher resolution elevation data

The default elevation data used by Ortho4XP is from [Viewfinder Panorama](https://viewfinderpanoramas.org) which is a dataset maintained by Jonathan de Ferranti. Information on the specific data provided can be found [here](https://viewfinderpanoramas.org/dem3.html). Different elevation data can be used with Ortho4XP, two of which can be automatically downloaded using Ortho4XP provided by the U.S. Geological Survey (USGS) National Elevation Dataset (NED).

To use NED 1" or NED 1/3", simply select the preferred option in the [Ortho4XP Config window](https://github.com/shred86/Ortho4XP/wiki/User-Interface-&-Settings#ortho4xp-config-window) `custom_dem` dropdown. As mentioned in the global configuration file section above, `custom_dem` field is empty but Ortho4XP will defaults to "Viewfinderspanorama". Also, this setting is not saved to the global configuration file, so each time you launch Ortho4XP, it will be reset. It is, however, saved to each tile configuration file.

