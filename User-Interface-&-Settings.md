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

The Ortho4XP Config window is where you can set configuration options globally and for each individual tile. Clicking a setting name will provide information on that specific setting. That same information is provided below for reference.

Vector data
* **apt_smoothing_pix** - How much gaussian blur is applied to the elevation raster for the look up of altitude over airports. Unit is the evelation raster pixel size.
* **road_level** - Allows to level the mesh along roads and railways. Zero means nothing such is included; "1" looks for banking ways among motorways, primary and secondary roads and railway tracks; "2" adds tertiary roads; "3" brings residential and unclassified roads; "4" takes service roads, and 5 finishes with tracks. Purge the small_roads.osm cached data if you change your mind in between the levels 2-5.
* **road_banking_limit** - How much sloped does a roads need to be to be in order to be included in the mesh levelling process. The value is in meters, measuring the height difference between a point in the center of a road node and its closest point on the side of the road.
* **lane_width** - With (in meters) to be used for buffering that part of the road network that requires levelling.
* **max_levelled_segs** - This limits the total number of roads segments included for mesh levelling, in order to keep triangle count under control in case of abundant OSM data.
* **water_simplification** - In case the OSM data for water areas would become too large, this parameter (in meter) can be used for node simplification.
* **min_area** - Minimum area (in km^2) a water patch needs to be in order to be included in the mesh as such. Contiguous water patches are merged before area computation.
* **max_area** - Any water patch larger than this quantity (in km^2) will be masked like the sea.
* **clean_bad_geometries** - When set, all OSM geometries are checked for self-intersection and merged between themselves in case of overlapping, allowing (hopefully!) to go around most OSM errors. This is computationally expensive, especially in places where OSM road/water data is detailed, and this is the reason for this switch, but if you are not in a hurry it is probably wise leaving it always activated.
* **mesh_zl** - The mesh will be preprocessed to accept later any combination of imageries up to and including a zoomlevel equal to mesh_zl. Lower value could save a few tens of thousands triangles, but put a limitation on the maximum allowed imagery zoomlevel.

Mesh
* **curvature_tol** - This parameter is intrinsically linked the mesh final density. Mesh refinement is mostly based on curvature computations on the elevation data (the exact decision rule can be found in _ triunsuitable() _ in Utils/Triangle4XP.c). A higher curvature tolerance yields fewer triangles.
* **apt_curv_tol** - If smaller, it supersedes curvature_tol over airports neighbourhoods.
* **apt_curv_ext** - Extent (in km) around the airports where apt_curv_tol applies.
* ** coast_curv_tol** - If smaller, it supersedes curvature_tol along the coastline.
* ** coast_curv_ext** - Extent (in km) around the coastline where coast_curv_tol applies.
* ** limit_tris** - If non zero, approx upper bound _in millions_ on the number of final triangles in the mesh. Note: When 0 we impose a hard limit of 5M, to keep X-Plane comfortable. For high resolution DEMS you _should_ use it.
* ** min_angle** - The mesh algorithm will try to not have mesh triangles with (smallest for water / second smallest for regular land) angle less than the value (in deg) of min_angle.
* ** sea_smoothing_mode** - Zero means that all nodes of sea triangles are set to zero elevation. With mean, some kind of smoothing occurs (triangles are levelled one at a time to their mean elevation), None (a value mostly appropriate for DEM resolution of 10m and less), positive altitudes of sea nodes are kept intact, only negative ones are brought back to zero, this avoids to create unrealistic vertical cliffs if the coastline vector data was lower res.
* ** water_smoothing** - Number of smoothing passes over all inland water triangles (sequentially set to their mean elevation).
* ** iterate** - Allows to refine a mesh using higher resolution elevation data of local scope only (requires Gdal), typically LIDAR data. Having an iterate number is handy to go backward one step when some choice of parameters needs to be revised. REQUIRES cleaning_level=0.

Masks
* **mask_zl**
* **masks_width**
* **masking_mode**
* **use_masks_for_inland**
* **imprint_masks_to_dds**
* **distance_masks_too**
* **masks_use_DEM_too**
* **masks_custom_extent**

DSF/Imagery
* **high_zl_airports**
* **cover_extent**
* **cover_zl**
* **water_tech**
* **ratio_bathy**
* **ratio_water**
* **overlay_lod**
* **sea_texture_blur**
* **normal_map_strength**
* **terrain_casts_shadow**
* **use_decal_on_terrain**
* **fill_nodata**

## Tiles collection and management window
![Tiles collection and management](https://github.com/shred86/Ortho4XP/assets/32663154/2c83cd8f-13ff-4d72-99f3-958551662c0b)


## Preview custom zoomlevels window
![Preview custom zoomlevels](https://github.com/shred86/Ortho4XP/assets/32663154/ba896024-3795-4ade-a478-6c462d7e8195)
