JSxCAD operates on [shape](https://github.com/jsxcad/JSxCAD/blob/master/api/v1/Shape.js) objects. Each [shape](https://github.com/jsxcad/JSxCAD/blob/master/api/v1/Shape.js) contains a [lazy geometry](https://github.com/jsxcad/JSxCAD/blob/master/geometry/lazy/main.js), and each lazy geometry contains geometry. Geometry can be an instance of assembly, [solid](https://github.com/jsxcad/JSxCAD/tree/master/geometry/solid), [paths](https://github.com/jsxcad/JSxCAD/tree/master/geometry/paths), [z0Surface](https://github.com/jsxcad/JSxCAD/tree/master/geometry/z0surface), or [points](https://github.com/jsxcad/JSxCAD/tree/master/geometry/points).


```
Shape
    lazyGeometry: 
        geometry:
            assembly, solid, Z0Surface, paths, or points:
```

More information on each of these components:

# Shape

A shape is the user api level wrapper for geometry which is exposed through the api. Shape provides some high level functions such as translate or scale. Built in shape primitives like cube or sphere return an instance of shape.

## Lazy Geometry

A lazyGeometry is a lower level wrapper for geometry. It provides its own methods for how to work and transform the geometry such as .intersection, .union, .transform.

### Geometry

Geometry serves as a container for Assembly, Solid, Paths, Z0Surface. Geometry also provides functions to convert to other geometry types such as toDisjointGeometry, toGeometry, toPaths, toSolid, toZ0Surface.

#### Assembly

An Assembly is an array of other geometries.

#### Solid

Solid is an array of arrays of vectors of 3 points in xyz which make up an space. Each set of three points makes up a polygon in the surface of the shape. A solid has volume. 

#### Paths

Paths is an array of arrays of vectors of three points which define paths through 3D space. A path has a direction based on the order of the points.

#### Z0Surface

A Z0Surface is an array of vectors of three points on a plane which define a path enclosing a surface. The inside of the surface is defined as the area enclosed to the left of the path. A surface can be defined by multiple co-planar non-intersecting paths to create a surface with holes.

#### Points

Points is an array of vectors of 3 points in xyz which simply define points in 3D space.

Because each of these representations is an array of vectors of length 3 it is easy to convert from one to another using built in functions like toPoints()

# Other Notes on Geometry

### disjointGeometry 

You can convert a geometry to a disjointGeometry with the .toDisjointGeometry function. disjointGeometry is geometry with the overlapping parts removed to form an empty shell.