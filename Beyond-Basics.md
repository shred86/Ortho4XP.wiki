There are a number of ways to use customize Ortho4XP but this section will provide some of the more common customizations. This section assumes the user has already read the [Creating Tiles](https://github.com/shred86/Ortho4XP/wiki/Creating-Tiles) page.

# Higher zoom level orthophotos near airports

Since aircraft start off on the surface of an airport or are generally in the lower altitude structure near airports, users may prefer to have higher zoom level orthophotos. This is obviously also applicable to any area where lower altitude flying is anticipated. Ortho4XP provides the option to specify different zoom levels within a tile.

1. Set the active tile to the location of the airport of interest using the [Tiles collection and management window](https://github.com/shred86/Ortho4XP/wiki/User-Interface-&-Settings#tiles-collection-and-management-window).

2. Open the [Preview custom zoomlevels window](https://github.com/shred86/Ortho4XP/wiki/User-Interface-&-Settings#preview-custom-zoomlevels-window) which will open to the active tile selected in the previous. Click the "Preview" button in the top left of the window to load a map to find the airport of interest. Move the map around by holding the mouse button 2 (right click) and moving the mouse around.

3. Once the airport is identified, change the "Zoomlevel" under "Preview params" in the top left to "13" and click "Preview". This provides a more zoomed in view as there is currently no way to zoom in on a given map. This will reset the view to the northwest corner of the tile so move the map around to find the airport again. The "Source" under the "Preview params" can also be changed to preview different imagery providers.

_Note: Lower ZL imagery is not always representative of higher ZL imagery. Since ZL13 is the highest option for previewing, it may not reflect the actual ZL used for the tile._

4. Specify the imagery "Source" and ZL for use at the airport, hold Control and mouse click button 1 (left click) to specify an area to use higher ZL orthophoto which will be indicated by a box that matches the color of the ZL option selected. You can use different ZLs within a tile and overlapping is not an issue (the higher ZL imagery will take priority if parts of it overlap another tile). For any part of the tile that isn't set to a specific ZL, the default source and ZL set in the [Main window](https://github.com/shred86/Ortho4XP/wiki/User-Interface-&-Settings#main-window) is used. An example of ZL18 directly at and immediately surrounding the airport and ZL17 nearby the airport might look something like the screenshot below.

![custom tile ZL](https://github.com/shred86/Ortho4XP/assets/32663154/c25eed98-b05e-4144-ae4d-3c1ba691c7cf)

5. Select "Apply" and repeat the process for other airports/areas as desired. Build the tile as explained in the [Creating Tiles page](https://github.com/shred86/Ortho4XP/wiki/Creating-Tiles).

_Note: If you plan on building the tile(s) at a later time, make sure to save your work by selecting "Write Tile Cfg" in the [Ortho4XP Config window](https://github.com/shred86/Ortho4XP/wiki/User-Interface-&-Settings#ortho4xp-config-window). This is automatically performed when you build tiles during the "Build Imagery/DSF" step._
