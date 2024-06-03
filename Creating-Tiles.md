Building tiles can be accomplished individually or as a batch. For first time users, consider creating an individual tile first to make sure everything is functioning as expected before creating a large batch of tiles.

# Building a single tile

1. Specify the region for building a tile by opening the [Tiles collection and management window](https://github.com/shred86/Ortho4XP/wiki/User-Interface#tiles-collection-and-management-window) and double-clicking the desired area to set that as the active tile indicated by a yellow box. The latitude and longitude in the top left corner of the [Tiles collection and management window](https://github.com/shred86/Ortho4XP/wiki/User-Interface#tiles-collection-and-management-window) should match the latitude and longitude in the top left corner of the [main window](https://github.com/shred86/Ortho4XP/wiki/User-Interface#main-window).

2. Build the tile by clicking "All in one" in the [main window](https://github.com/shred86/Ortho4XP/wiki/User-Interface#main-window) at which point you should see text in the output window as the tile is built.

# Building multiple tiles

1. Specify the regions for building tiles in the [Tiles collection and management window](https://github.com/shred86/Ortho4XP/wiki/User-Interface#tiles-collection-and-management-window) by holding Shift and clicking (left) the desired areas which will be indicated by a red box.

2. On the left side of the same window under "Batch build tiles", select the top five options, "Assemble vector data", "Triangulate 3D mesh", "Draw water masks", "Build imagery/DSF" and "Extract overlays". Select "Batch Build" and text in the [main window](https://github.com/shred86/Ortho4XP/wiki/User-Interface#main-window) output section should start appearing as the tiles are being built.

# Setting up X-Plane

There's a couple steps that need to be accomplished to make everything work correctly with X-Plane.

1. When Ortho4XP creates tiles, the extracted overlays are folder titled "yOrtho4XP_Overlays" is built which is located in the base Ortho4XP directory. Move or copy the "yOrtho4XP_Overlays" folder to X-Plane's Custom Scenery directory (e.g. `/Users/pilot/X-Plane 12/Custom Scenery`).

2. When X-Plane is launched, the "Custom Scenery" directory is searched and if new scenery files are detected, they are added to the `scenery.ini` file located in that same directory. This file determines the order in which scenery is loaded/prioritized and will need to be adjusted for everything to load correctly. Launch X-Plane and after getting to the main menu, quit X-Plane and open the `scenery.ini` file located in X-Plane Custom Scenery directory. Several entries will be present but the ones that need to be moved are those the Ortho4XP produced overlay and tiles folders. Move the `SCENERY_PACK Custom Scenery/yOrtho4XP_Overlays/` and `SCENERY_PACK Custom Scenery/zOrtho4XP_+33-112/` to the bottom. For an X-Plane install with only the default U.S. scenery and no other scenery add-ons, the file should look like the picture below:

![scenery file](https://github.com/shred86/Ortho4XP/assets/32663154/a6578dfe-27d8-4082-8a0a-ef762982156c)

If multiple tiles were built, then multiple lines for each tile will be present (zOrtho4XP_+xx-xxx).

For more information on organizing the scenery.ini file, refer to the explanation on the [simHeaven FAQ](https://simheaven.com/).