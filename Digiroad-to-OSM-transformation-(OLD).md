Transformation of Digiroad gpkg-data to an osrm-compatible osm file
===================================================================

What you need to run the script
-------------------------------

- Docker (from package docker.io on Ubuntu/Cubbli)
- ogr2ogr (from package gdal-bin on Ubuntu/Cubbli)
- ogr2osm (from pip)
- Digiroad K-aineisto (from [here](https://ava.vaylapilvi.fi/ava/Tie/Digiroad/Aineistojulkaisut/latest/KokoSuomi_Digiroad_K_GeoPackage.zip))

Invoking the script
-------------------

(From the directory where the script is located)

	./transform_to_osm.sh XXXX path/to/KokoSuomi_Digiroad_K_GeoPackage.gpkg

where `XXXX` is the number of a free port on the system.
The port need not and should not be open to the outside world,
because it will be used by an unauthenticated database that is accessed locally.

Technical overview
------------------

The idea is to extract the gpkg-data into a database,
perform some SQL-queries on it to get the data needed by osrm
and finally convert it to an osm file usable by the osrm tools.
The script launches a PostGIS databse container,
extacts the gpkg data into it using ogr2ogr,
runs an SQL query to combine the link and speed limit tables
and finally uses ogr2osm to convert the combined table into an osm file.

Potential improvements (that may or may not be worth pursuing)
--------------------------------------------------------------

- Currently the script waits for a flat 5 seconds for the database container to get up and running.
  This may be excessive, so find a way to ask the container when it's ready before proceeding.
- Write an actual program to do this in order to avoid dependencies and so on.
  This could potentially use ogr2osm as a library and query the gpkg file directly using sqlite.