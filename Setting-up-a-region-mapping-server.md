*Region mapping* is the process of matching a value in a CSV file to a pre-defined boundary, such as a postcode, local government area or electorate. The allowed boundaries for a given TerriaJS instance are given in a file such as `wwwroot/data/regionMapping.json`.

This is the current method to create a new set of boundaries not currently supported by TerriaJS:

1. Prepare the shapefiles. 

  * One shapefile should contain all the polygons. 
  * There should be a `FID` (case-sensitive) attribute, numbering each polygon starting from 0. If no FID attribute is present, use ogr2ogr to add it: 

    `ogr2ogr -f "ESRI Shapefile" precincts-fid.shp precincts.shp -sql 'select FID,* from precincts'` 

  * There should be an attribute containing the identifiers you wish to match against (eg, for postcode boundaries, a `postcode` attribute containing the 4 digit codes themselves).
  * The projection should be EPSG:4326 (unprojected lat/long on WGS84).

2. Install GeoServer. The instance used by National Map is on AWS, available at geoserver.nationalmap.nicta.com.au.

3. Using the GeoServer web interface, create a data store of type `Directory of spatial files (shapefiles)`.

4. Upload the shapefile (.shp, .shx, .dbf and .qix) into the appropriate directory. For National Map's server, this is `/mnt/data/region_map/shape_files/`.

5. Create a style called `region_fid`. Paste the contents of [this Gist](https://gist.github.com/stevage/767779515f037e1d1427).

6. Under *Layers > Add a New Resource*, find the new shapefile name and click *Publish* 

7. Set these properties:
  * Declared SRS: EPSG:4326
  * Click "Compute from data" and "Compute from native bounds" to set the bounding box.
  * On the *Publishing* page, set `region_fid` as the *Default Style*


