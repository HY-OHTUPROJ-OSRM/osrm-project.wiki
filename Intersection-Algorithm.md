The [Polygonal-Intersections](https://github.com/HY-OHTUPROJ-OSRM/Polygonal-Intersections) repository contains an algorithm to determine which of the given line segments intersect any of the given polygons. The algorithm comes with a GUI application for testing, and a separate CLI that's to be called from [routing-api](https://github.com/HY-OHTUPROJ-OSRM/routing-api).

## Build instructions
### CLI
1. If you're on Windows, install a build of GCC such as [MinGW-w64](https://www.mingw-w64.org/downloads/) and make sure the folder containing `g++` is in Path.

2. Run `make cli`

The program will be placed `bin/cli`.
### GUI
⚠️ **Note: Building the GUI application using the provided [Makefile](https://github.com/HY-OHTUPROJ-OSRM/Polygonal-Intersections/blob/master/Makefile) is currently only supported on Windows.**

The GUI can be built on Windows as follows:

1. Install a build of GCC for Windows such as [MinGW-w64](https://www.mingw-w64.org/downloads/).

2. Run `make gui_dirs`

3. Place the C and C++ standard library binaries from the compiler in the `bin/gui` folder that was created.

4. The GUI uses the [SFML](https://www.sfml-dev.org/) library. Unless the compiler you use is listed on the library's [download page](https://www.sfml-dev.org/download/sfml/2.6.1/), you will need to [build it from source](https://www.sfml-dev.org/tutorials/2.6/compile-with-cmake.php).

5. Place the DLLs from SFML in `bin/gui` and add the `include` folder from the SFML zip file to Path.

6. Make sure you have the folder containing `g++.exe` in Path.

7. Run `make gui`. (If you don't want to do the previous step, you can also run `make gui CXX=[path to g++]/g++`.)

The program will be placed in `bin/gui`.

## Testing

The following commands related to tests are supported:

* `make tests`: Builds the unit tests.

* `make run_tests`: Builds and runs the unit tests.

* `make coverage.info`: Builds and runs the unit tests and generates a machine-readable coverage report using LCOV.

* `make cov`: Builds and runs the unit tests and generates a coverage report in HTML. The report can be viewed by opening `htmlcov/index.html` in a browser.

* `make gcovr`: Builds and runs the unit tests and generates a coverage report using Gcovr instead of LCOV. Unlike the report generated with LCOV, this report contains branch coverage information. However, not every branch detected is actually relevant. The report can be viewed by opening `gcovr/coverage.html` in a browser.

The coverage report from the latest commit in the repository is on [Codecov](https://app.codecov.io/gh/HY-OHTUPROJ-OSRM/Polygonal-Intersections/).

## CLI Usage

Currently the program `Polygonal-Intersections` takes no command line arguments. Instead, the polygons and line segments are sent via standard input in the following format.

### Input

The header of the input contains the number of polygons and paths.

| Offset | Size | Description |
| ------ | ---- | ----------- |
|   0x00 |    8 | Number of polygons |
|   0x08 |    8 | Number of paths |
|   0x10 |      | Polygon list |
|        |      | Path list |

Each polygon on the polygon list is given in the following format:

| Offset | Size | Description |
| ------ | ---- | ----------- |
|   0x00 |    8 | Number of vertices |
|   0x08 |      | Vertex list |

Each vertex on the vertex list is represented as a pair of 32-bit signed integers.

The path list immediately follows the polygon list. Each path on it is given in the following format:

| Offset | Size | Description |
| ------ | ---- | ----------- |
|   0x00 |    8 | Number of vertices |
|   0x08 |      | Vertex list |
|        |      | Node ID list |

The Node ID list immediately follows the vertex list, and each node ID on it is given as a 64-bit unsigned integer. Each vertex on the vertex list has a corresponding node ID on the node ID list at the same index.

### Output

The program sends its results to standard output. The output represents all of the given line segments that intersect the polygon. Each of those segments is only identified by the node IDs of its endpoints, not by their coordinates. The program sends all unordered node ID pairs that correspond to the line segments that intersect the polygon. **Note: Segments fully inside the polygon count as intersecting.** Once the program finishes successfully, all of those segments will have been sent.

## Algorithm

The main algorithm is contained in the function [`PolygonalChain::for_each_intersecting_segment`](https://github.com/HY-OHTUPROJ-OSRM/Polygonal-Intersections/blob/6ee0b1567fb0402ae5a33e0cefb834e121fa7844/source/algorithm/polygon.h#L72). It iterates all line segments of the polygonal chain that intersect with the given multipolygon and calls the given function `f` with their IDs. The algorithm first checks if the starting point of the chain is inside the multipolygon and sets the `inside` variable accordingly. Then it checks for intersections between each segment of the chain and the multipolygon. When a segment crosses the edge at least once, the algorithm checks if its end point is inside the multipolygon and updates the `inside` variable. On each iteration, if the segment crosses the edge or it's completely inside the polygon, the function `f` is called with its ID.

### Checking if a point is inside a polygon

The algorithm to determine if a given point is inside a polygon is in the function [`Polygon::contains`](https://github.com/HY-OHTUPROJ-OSRM/Polygonal-Intersections/blob/6ee0b1567fb0402ae5a33e0cefb834e121fa7844/source/algorithm/polygon.cpp#L3). It casts a ray vertically downwards from the point and counts the number of times it crosses from one side of the polygon to the other modulo 2. If that number is even, the point is considered the be outside of the polygon, and otherwise it's considered to be inside. Some special cases are handled to ensure that points on the edge of the polygon are considered inside, and vertical edges overlapping with the ray are handled properly. There is a short description of this algorithm [on Wikipedia](https://en.wikipedia.org/wiki/Point_in_polygon#Ray_casting_algorithm). Checking if a point is inside a multipolygon is as simple as checking if it's inside any of the polygons it consists of, as shown in [`MultiPolygon::contains`](https://github.com/HY-OHTUPROJ-OSRM/Polygonal-Intersections/blob/6ee0b1567fb0402ae5a33e0cefb834e121fa7844/source/algorithm/polygon.cpp#L69).

### Checking if two line segments intersect

The algorithm to determine if two line segments intersect is in the function [`find_intersection`](https://github.com/HY-OHTUPROJ-OSRM/Polygonal-Intersections/blob/6ee0b1567fb0402ae5a33e0cefb834e121fa7844/source/algorithm/line_segment.cpp#L4). It interprets the line segments as images of linear interpolation functions $l_{1}, l_{2}: [0, 1] \cap \mathbb{Q} \rightarrow \mathbb{Q}^{2}$. First the algorithm checks if the line segments are parallel by calculating the determinant of the $2 \times 2$ matrix whose columns are the direction vectors of the segments (this operation is also known as a "wedge product").   

In the case where the line segments aren't parallel, it calculates the parameters $t_{1}$ and $t_{2}$ for the corresponding extended functions $\mathbb{Q} \rightarrow \mathbb{Q}^{2}$ at the intersection point and then checks if both parameters are within $[0, 1]$. If they are, the line segments intersect and the algorithm returns the parameter $t_{1}$ of the intersection point for the first line segment, i.e. the unique value for $t_{1}$ with which $l_{1}(t_{1})$ is on the second line segment. Otherwise they don't intersect, and the function returns [`std::nullopt`](https://en.cppreference.com/w/cpp/utility/optional/nullopt).

If the line segments are parallel, the algorithm checks if they are also collinear. If they are collinear and overlap with each other, the algorithm returns the smallest possible value for the parameter $t_{1}$ with which $l_{1}(t_{1})$ is on the second line segment.  Otherwise they don't intersect and [`std::nullopt`](https://en.cppreference.com/w/cpp/utility/optional/nullopt) is returned.

### Checking if a line segment intersects with the edge of a multipolygon

The [`MultiPolygon::edge_intersects`](https://github.com/HY-OHTUPROJ-OSRM/Polygonal-Intersections/blob/6ee0b1567fb0402ae5a33e0cefb834e121fa7844/source/algorithm/polygon.cpp#L78) function iterates all edge segments of the multipolygon and checks if any of them intersects with the line segment using the [`find_intersection`](https://github.com/HY-OHTUPROJ-OSRM/Polygonal-Intersections/blob/6ee0b1567fb0402ae5a33e0cefb834e121fa7844/source/algorithm/line_segment.cpp#L4) function.

### Handling node IDs

The [`NodeAwarePolygonalChain`](https://github.com/HY-OHTUPROJ-OSRM/Polygonal-Intersections/blob/6ee0b1567fb0402ae5a33e0cefb834e121fa7844/source/cli/main.cpp#L34) struct is a simple wrapper around the [`PolygonalChain`](https://github.com/HY-OHTUPROJ-OSRM/Polygonal-Intersections/blob/6ee0b1567fb0402ae5a33e0cefb834e121fa7844/source/algorithm/polygon.h#L60) struct that stores node IDs corresponding to its vertices. In the [`main`](https://github.com/HY-OHTUPROJ-OSRM/Polygonal-Intersections/blob/6ee0b1567fb0402ae5a33e0cefb834e121fa7844/source/cli/main.cpp#L45) function of the CLI, each polygonal chain is stored as an instance of it and the [`PolygonalChain::for_each_intersecting_segment`](https://github.com/HY-OHTUPROJ-OSRM/Polygonal-Intersections/blob/6ee0b1567fb0402ae5a33e0cefb834e121fa7844/source/algorithm/polygon.h#L72) function is called for them with a lambda that writes the node IDs of each intersecting segment to standard output.

### Time complexity

The time complexity of the algorithm is $O(nm)$ where $n$ is the total number of vertices in the polygonal chains and $m$ is the total number of vertices in the polygons.

## Minimum and maximum values for coordinates

Each coordinate of a vertex needs to be within $[1-2^{30}, 2^{30}-1]$.

## Potential improvements

[todo]