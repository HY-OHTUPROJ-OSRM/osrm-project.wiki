## Overview

An application based on [OSRM](https://github.com/Project-OSRM) for drawing roadblocks and traffic zones on a map and dynamically recalculate roads speeds without costly recalculation of the entire routing data.

This repository (`osrm-project`) contains mainly documentation and the deployment config for the application. The application itself consists of multiple repositories, which are explained in [Architecture](https://github.com/HY-OHTUPROJ-OSRM/osrm-project/wiki/Architecture).

## Table of Contents

- [Architecture](https://github.com/HY-OHTUPROJ-OSRM/osrm-project/wiki/Architecture)
  - Overview of the system's architecture
  - Key components and their roles
  - How components interact with eachother

- [Deployment](https://github.com/HY-OHTUPROJ-OSRM/osrm-project/wiki/Deployment)
  - Deployment of the application to OpenShift
  - Changing the route dataset in OpenShift

- [Digiroad to OSM transformation](https://github.com/HY-OHTUPROJ-OSRM/osrm-project/wiki/Digiroad-to-OSM-transformation)
  - Steps to transform Digiroad data to OSM format
  - Tools and scripts used
  - Values changed from Digiroad to OSM

- [Digiroad route types](https://github.com/HY-OHTUPROJ-OSRM/osrm-project/wiki/Digiroad-Route-Types)

- [Getting Started](https://github.com/HY-OHTUPROJ-OSRM/osrm-project/wiki/Getting-Started)
  - Setting up a local development environment
  - [Fail-safe guide for MacOS](https://github.com/HY-OHTUPROJ-OSRM/osrm-project/wiki/Getting-started-on-macOS-with-Docker)

- [HTTP Interface for routing-api](https://github.com/HY-OHTUPROJ-OSRM/osrm-project/wiki/HTTP-Interface-for-routing%E2%80%90api)
  - Available routes and their descriptions
  - Request and response data formats

- [DRL](https://github.com/HY-OHTUPROJ-OSRM/osrm-project/wiki/drl)
  - How to build the algorithm
  - How to test the algorithm
  - Binary formats for input and output data
  - How the algorithm works

- [Intersection Algorithm](https://github.com/HY-OHTUPROJ-OSRM/osrm-project/wiki/Intersection-Algorithm)
  - How to build the algorithm
  - How to test the algorithm
  - Binary formats for input and output data
  - How the algorithm works
  - How the algorithm could be improved

- [Project Organization](https://github.com/HY-OHTUPROJ-OSRM/osrm-project/wiki/Project-Organization)
  - Definition of Done
  - Branching Strategy
