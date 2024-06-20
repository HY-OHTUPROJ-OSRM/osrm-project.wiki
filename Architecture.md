![image](https://github.com/HY-OHTUPROJ-OSRM/osrm-project/assets/117186747/e030b619-2cb6-425a-8171-61b4e6c8530d)

## Front end

The [routing-front](https://github.com/HY-OHTUPROJ-OSRM/routing-front) repository contains the part of the software that the user interacts with. It allows the user to define polygonal roadblocks and speed zones on a map and find a route between any two points while taking the polygons into account. Editing and removing polygons is also supported. Map functionalities are based on the react-leaflet library, which makes the visualization of routes and polygons easy. The front end is done in React, making it possible to create polygons and routes on a one page principle.

The structure of the front end consists of the map, a form for routing, a list of the existing polygons and a form for adding a new polygon. The polygons, the start and end points of the route, as well as the route that was calculated between them are displayed on the map. On the top right corner of the map, there are buttons for drawing a new polygon, editing existing polygons and adding markers for the start and end points of the route. When the user draws a new polygon on the map, its coordinates will be automatically filled into the form. The list of polygons displays the name of each polygon and allows the user to delete them. The routing form allows entering precise coordinates for the start and end points instead of placing them on the map using the mouse.

Each polygon can be either a roadblock or a speed zone. Roadblocks completely prevent routing through them, while speed zones affect the speeds of the roads inside them. There are four different types of speed zones:
- Constant: All speeds are set to the given value
- Multiplier: All speeds are multiplied by the given value
- Offset: All speeds are adjusted by a fixed amount, either up or down
- Cap: All speeds above the given value are set to that value, other speeds are not affected

When multiple speed zones overlap, the one that gives the lowest speed is considered at each point.

## OSRM
[osrm-backend](https://github.com/Project-OSRM/osrm-backend) serves as the main routing engine. Since it supports blocking certain road segments using its `osrm-contract` tool, no changes needed to be done to the actual routing algorithm. When calling `osrm-contract`, blocked road segments are given as pairs of IDs for their vertices.

## Polygonal-Intersections

The [Polygonal-Intersections](https://github.com/HY-OHTUPROJ-OSRM/Polygonal-Intersections) repository contains a program for finding the road segments that intersect the given polygons. See the [wiki page](https://github.com/HY-OHTUPROJ-OSRM/osrm-project/wiki/Intersection-Algorithm) for more info.

## API

The polygons and routes the user gives are sent to [routing-api](https://github.com/HY-OHTUPROJ-OSRM/routing-api), where they were also received from at the start of the session. The interactions between the front end and the API are:
- The front end asks for a list of all polygons, and the API sends it
- The front end sends a list of added and deleted polygons, and the API replies with a status code
  - When modifying a polygon, the old polygon is deleted and the new one is added
- The front end asks route between two points, and the API send it

The API is the central component of the software. When the user adds, modifies or deletes polygons, it makes the appropriate changes to the PostGIS database and calls `osrm-contract` (a part of osrm-backend) to update traffic data for the affected road segments. When adding or modifying polygons, it finds those segments using the [intersection algorithm](https://github.com/HY-OHTUPROJ-OSRM/osrm-project/wiki/Intersection-Algorithm). When the front end asks for a route between two points, it forwards the query to `osrm-routed` (the HTTP interface of osrm-backend) and replies with the route data received from it.

## PostGIS

The routing data in the PostGIS database consists of the output of the command `osm2pgsql --slim` with [route-data.osm](https://github.com/HY-OHTUPROJ-OSRM/routing-api/blob/main/route-data.osm) (converted from Digiroad) as input, with the addition of a `zones` table containing the polygon geometry for polygons. The schema is currently defined in the script [create_database.sh](https://github.com/HY-OHTUPROJ-OSRM/routing-api/blob/main/create_database.sh). The polygon table uses the WGS 84 Web Mercator projection (SRID 3857) matching the Digiroad material.

## Container structure

Polygonal-Intersections, osrm-backend and the API all run in the same container. PostGIS and routing-front both run in their own containers.
