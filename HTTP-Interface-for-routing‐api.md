
## Overview
This documentation provides details about the available HTTP routes for routing-api. These routes facilitate status updates, polygon additions/deletions, and route requests.

All routes should begin with the base url where routing-api is currently running

## Routes

### 1. `/status`

**Description:** Sends status update of road speed change happening in traffic component. Responds with status, progress: percentage and estimate, where percentage informs how far along the process it currently is and estimate returns the expected time of completion.

**Method:** `GET`

**Response Example:**
```json
{
  "status": "processing",
  "progress": {
    "percentage": 60,
    "estimate": "2024-06-27T13:32:20.729Z"
  }
}
```
### 2. `/zones/diff`

**Description:** Takes as payload data a json object data, which contains objects added, with geojson data for polygon to be added / modified and another object `deleted`, which contains a list of polygon ids to be deleted. if a polygon is modified its id is also sent in `deleted` and it will be deleted and replaced on backend.


**Method:** `POST`


**Request data**
```json
data:
{
  "added": [
    {
      "type": "Feature",
      "geometry": {
        "type": "Polygon",
        "coordinates": [...]
      },
      "properties": {
         id: 1,
         type: "roadblock",
         name: "Blocked area,
         effectValue: 10
      }
    },
    ...
  ],
  "deleted": [
    "1",
    "2",
    ...
  ]
}
````
**Response Example:**
  status 201

### 3. `/route`

**Description:** Route http should also be given the parameters of the route to be fetched, which will be requested from osrm-back. the entire route should be of form:

 `route/v1/driving/${coordinates}?overview=false&alternatives=true&steps=true&geometries=geojson`

where coordinates should be transformed from:

start position: lat: 60.16644607513787, long: 24.930124282836918

destination position: 60.16845321362492, long: 24.939050674438477

to a new form of:
24.930124282836918,60.16644607513787;24.939050674438477,60.16845321362492
where the startposition and end position coordinates are given longtitude first separated from latitude with a comma, and both position separated with a ";".

**Method:** `POST`


**Response Example:**
```json
{
  "code": "Ok",
  "routes": [
    {
      "weight_name": "routability",
      "weight": 227.7,
      "duration": 227.7,
      "distance": 1947.4,
      "legs": [
        {
          "summary": "Mäkelänkatu, Sturenkatu",
          "weight": 227.7,
          "duration": 227.7,
          "distance": 1947.4,
          "steps": [
            {
              "mode": "driving",
              "driving_side": "right",
              "name": "Isonniitynkatu",
              "distance": 44.2,
              "duration": 4,
              "geometry": {
                "coordinates": [
                  [24.941, 60.168],
                  [24.942, 60.169],
                  [24.943, 60.170]
                ],
                "type": "LineString"
              },
              "intersections": [
                {
                  "out": 0,
                  "entry": [true],
                  "bearings": [279]
                }
              ],
              "maneuver": {
                "bearing_after": 279,
                "bearing_before": 0,
                "modifier": "right",
                "type": "turn"
              },
              "weight": 4
            },
            {...},
            {...},
         

          ]
        }
      ...
      ]
    }
  ],
  "waypoints": [
    {
      "hint": "TgABgPoqAYALAAAAHAAAALkBAAAMAAAAH_ZRQXr09EErSpZDd-dYQQsAAAAcAAAAuQEAAAwAAACcAAAAfKZ8AbmelgMAp3wBYKCWAwoAbxHdBSYi",
      "distance": 47.693402843,
      "name": "Isonniitynkatu"
    },
    {
      "hint": "NTsBgP___38FAAAAFgAAAAAAAAB8AAAAWsvOQBDXjEEAAAAAN6AJQwUAAAAWAAAAAAAAAHwAAACcAAAAReJ8AV-PlgOr4HwBYY-WAwAATwvdBSYi",
      "distance": 22.758156882,
      "name": "Hämeentie"
    }
  ]
}
````

From the response a route that can be displayed on map can be extracted by combining each routes all coordinates from 

routes.legs.geometry.coordinates

/route can return 2 possible routes, if there are 2 different options with similar durations

