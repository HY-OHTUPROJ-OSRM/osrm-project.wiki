OSRM project's documentation of the traffic feature [here](https://github.com/Project-OSRM/osrm-backend/wiki/Traffic).

Overview
---

To change weights of road segments for the purposes of routing while osrm-routed is running,
the routing-api re-runs osrm-contract with `--segment-speed-file` and a csv file with segment speeds as documented in the above link,
followed by executing osrm-datastore in order to update the routing data in osrm-routed shared memory segment.
In order for this to work, osrm-routed must be run with `--shared-memory` and `--algorithm ch`.

Setting `edge_speed_in_km_h` in the segment speed file to 0 completely prevents osrm from routing through a road segment.
This is how roadblocks are implemented in routing-api.