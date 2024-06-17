What you need
-------------

- [The conversion tool](https://github.com/HY-OHTUPROJ-OSRM/dr2osm)
- [The Digiroad geopackage](https://ava.vaylapilvi.fi/ava/Tie/Digiroad/Aineistojulkaisut)

Instructions
------------

The dependencies for building the tool are libsqlite3 and libproj,
both of which are available in the Cubbli package repository in the packages libsqlite3-dev and libproj-dev respectively.

The tool is built using the `build.sh` script.
Other than for debugging purposes, it should be given the argument `release` to enable compiler optimizations and disable assertions,
i.e. `./build.sh release`.
The resulting binary `dr2osm` should be executed with two arguments,
the first being the path to the source geopackage file and the second the one to the destination OSM file.

At the moment, the output is is always in the OSM XML format,
resulting in a very large file when converting the data of entire Finland.
To get a more manageably sized file,
the XML can be converted to the OSM PBF format,
for example by using the `osmconvert` tool available on Cubbli in the package osmctools.
By giving dr2osm `-` as the second argument,
its output can be piped directly into osmconvert followingly:

	dr2osm <input> - | osmconvert --out-pbf -o=<output> -

Technical overview
------------------

The entry point and main bulk of the program live in the file `dr2osm.c`.
After intialization the program is split roughly into two steps:

The first step is to query the link and speed limit data from the geopackage file using sqlite.
The geometry data is parsed, snapped to an integer grid and inserted one node at a time into an associative array
(implemented as a quadrant tree).
If a node does not have the same location as a previously seen node, it is assigned a unique ID and written out.
Otherwise it will use the ID of the previously seen node and not be output again.
In either case the node ID is added to the list of node IDs for the current link.
After the nodes for a particular link have been processed, the link itself is assigned an ID and its other metadata is processed.
The link ID followed by the list of node IDs and other data is then buffered to be written out later.

The second step is to simply write out the buffered link data for all the links as XML.

Memory allocation and buffering functionality is in the separate file `buffer.c`.
The program's memory management consists of reserving two large address ranges,
one each for the node and link buffers,
and committing memory to them as it is needed.
The lifetime of both buffers is the entire runtime of the program,
so no memory can be leaked and separate free calls are not necessary.

Potential improvements
----------------------

- Support directly outputting a PBF file to avoid passing several gigabytes of XML data between programs.
- Multithreading of node buffering. This accounts for around half of the program's runtime,
  but it is unclear exactly how much it can be sped up this way and whether or not it is worth the added complexity.
  Try it.