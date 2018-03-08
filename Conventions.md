Some general conventions used for when developping the matGeom library.

## Naming conventions

Functions usually start with a verb. Example: `createTetrahedron`, `intersectLinePlane`, `drawPolygon`...

is some case, the function name consists on the type of structure it works on, and on the quantity that the function returns. Examples:

* `meshSurfaceArea `-> returns the surface area of a mesh
* `polygonCentroid `-> returns the centroid of a polygon
* `polylineLength `-> returns the length of a polyline

## Function headers

All functions should provide a detailed header with the following information:

* first line is a summary of the function (used for the Contents.m)
* a list of possible syntaxes
* if possible, a working example
* a 'see also' section
* a separated footer with author(s) name, and date of creation.