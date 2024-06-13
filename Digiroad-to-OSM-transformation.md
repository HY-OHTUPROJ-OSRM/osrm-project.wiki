Transformation of Digiroad K data to an OSRM-compatible OSM file
===========================================================================

What you need
-------------

- [The conversion tool](https://github.com/HY-OHTUPROJ-OSRM/digiroad2osm)
- [The Digiroad geopackage](https://ava.vaylapilvi.fi/ava/Tie/Digiroad/Aineistojulkaisut)

Instructions
------------

Follow the build instructions in the README of the conversion tool.
Note, that the tool currently depends on
[libspatialite](https://www.gaia-gis.it/fossil/libspatialite/index)
version 5.1.0 or higher (it can be built with an older version, but it won't run to completion),
which in turn depends on a recent version of [libgeos](https://libgeos.org/).
While writing this, neither are in the Cubbli repository,
so they have to be built from source or obtained another way.
I'm working on it.

Technical overview
------------------

The conversion tool is implemented as an SQL script
([digiroad2osm.sql](https://github.com/HY-OHTUPROJ-OSRM/digiroad2osm/blob/master/digiroad2osm.sql)),
which is executed using libsqlite3 by the main program written in C.
This is because the geopackage format is implemented as a database schema on top of the sqlite file format.
The script first combines the way and speed limit data of the source into a routing table,
then creates a nodes table with all the unique points in the way geometries
and finally queries all the nodes followed by all the ways with references to the nodes they consist of.
The output of these final queries is then written out in OSM format by the main program.

The entry point and most OS-specific code of the main program is in
[main.c](https://github.com/HY-OHTUPROJ-OSRM/digiroad2osm/blob/master/main.c),
while the bulk of the actual functionality is in
[digiroad2osm.c](https://github.com/HY-OHTUPROJ-OSRM/digiroad2osm/blob/master/digiroad2osm.c).
This separation is intended to ease potentially porting the program to Windows or so.

Potential improvements
----------------------

- Support writing the output in PBF format for a smaller output file size.
- Eliminate the hard dependency on spatialite 5.1.0 OR statically link and distribute the binary.
- Rewrite the program and make it simpler. Focusing so much on SQL may not have served its purpose.