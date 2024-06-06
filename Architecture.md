![image](https://github.com/HY-OHTUPROJ-OSRM/osrm-project/assets/117186747/e030b619-2cb6-425a-8171-61b4e6c8530d)
## Structure

- Each component in software runs on its own docker container
- blahblah

## Frontend (OSRM-FRONT)
-The part of software that user interacts with. Makes the operation of software easy by allowing the user to define new polygons, see their created polygons and make a new route between two points on map taking into account the forbidden routes in given polygon areas. Map functionalities are based on react-leaflet library, which makes the visualization of routes and polygons easy. The frontend is done in React, making it possible to create polygons and routes on a one page principle. 

The structure of the frontend consists of two sidebars, and a form for routing as well as their respective map applications, which display the existing polygons, start and endpoint, as well as route between them. Polygonlist sidebar can be used to display the info on existing polygons, and a easy to use delete button to remove no longer needed polygons. In the other sidebar exists the polygon adding form. value name and type must be manually set, but the coordinates can be automatically filled by drawing a desired shape polygon on the map, after which the needed information on it is automatically added to the form. When all data fulfills the needed validations, the submit button become clickable, and user can now store their new polygon to the backend.

The polygons and routes user gives are sent to routing-api, where they are initially received from on session start. The interactions between frontend and backend are:
- User asks for a route between two points
- User receives the generated route data on the frontends map.
- User defines a new polygon area and gives it a type, which are sent to backend for storing them into SQL and validating them to be done properly.
- Upon session start user receives the already existing polygons, which are drawn on the leaflet map and listed in their designated sidebar.

Link to [routing-front](https://github.com/HY-OHTUPROJ-OSRM/routing-front)

## Routing-api

Routing-api is the central component in the software, which receives data from frontend, and handles storing it into the Postgres database, or calls for OSRM-backend for generating a route between two points. Routing-api sends the received route back to frontend upon completion. Routing-api also makes sure that OSRM-back's traffic components data is updated accordingly to defined polygon in Postgres. This way the roads inside defined polygons are given an extremely slow speed, making the routing algorithm inside OSRM-back avoid them at all cost.

Routing-api also contains the C++ executable for finding roads inside given polygon. Road data is stored inside the postgres database, which consists of the output of the command `osm2pgsql --slim` with [route-data.osm](https://github.com/HY-OHTUPROJ-OSRM/routing-api/blob/main/route-data.osm) (converted from Digiroad) as input, with the addition of a `zones` table containing the polygon geometry. The schema is currently defined in the script [create_database.sh](https://github.com/HY-OHTUPROJ-OSRM/routing-api/blob/main/create_database.sh). The polygon table uses the WGS 84 Web Mercator projection (SRID 3857) matching the Digiroad material.

Link to [Routing-api](https://github.com/HY-OHTUPROJ-OSRM/routing-api)
## OSRM-BACK
OSRM-BACK serves as the main routing engine. The additional functionality inside its traffic component gives it the ability to avoid forbidden roads, while no changes need to be done to the actual routing algorithm  inside OSRM-BACK

Link to [OSRM-BACK](https://github.com/Project-OSRM/osrm-backend)

## Traffic
Traffic is a profile feature inside OSRM-BACK, which can be given traffic values, to change the speedlimits of roads. It is used to dynamically update the speed limits of roads to 0 if they are inside a defined polygon.

## Postgres
Database is used for storing defined polygons and roads currently inside polygons. Routing-api fetches the defined polygons from database when user starts using the frontend component. When user creates a new polygon, the routing-api finds the roads inside it and updates their speed value inside database.

## Vol/road.osm
Vol is a static container, which stores the file road.osm containing the original road data for routing. OSRM-BACK uses it for receiving data for routing, and postgres database receives its road data from it upon the initialization of the software.