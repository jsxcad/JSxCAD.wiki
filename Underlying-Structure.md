JSxCAD operates on [shape](https://github.com/jsxcad/JSxCAD/blob/master/api/v1/Shape.js) objects. Each [shape](https://github.com/jsxcad/JSxCAD/blob/master/api/v1/Shape.js) contains a [lazy geometry](https://github.com/jsxcad/JSxCAD/blob/master/geometry/lazy/main.js), and each lazy geometry contains geometry. Geometry can be an instance of assembly, [solid](https://github.com/jsxcad/JSxCAD/tree/master/geometry/solid), [paths](https://github.com/jsxcad/JSxCAD/tree/master/geometry/paths), [z0Surface](https://github.com/jsxcad/JSxCAD/tree/master/geometry/z0surface), or [points](https://github.com/jsxcad/JSxCAD/tree/master/geometry/points).

```
Shape
    lazyGeometry: 
        geometry:
            assembly, solid, paths, or points:
```

More information on each of these components:

### Shape

### Lazy Geometry

### Geometry

### Assembly

### Solid

### Paths

### Points