CKAN is a data catalogue used by the Federal Government and several State Governments. Depending on its configuration, spatial files may be hosted directly (such as .geojson files), or it may contain links to WMS services.

CKAN does not have a simple filter for geospatial datasets, so the CKAN group type uses the CKAN API and several heuristics to attempt to locate them.

You can make this easier by:

- tagging all spatial CSV's `Aus-Geo-CSV`
- providing GeoJSON versions of all spatial files
