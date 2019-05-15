### JSxCAD provides the following methods in addition to all the ordinary javascript methods.

For each of these examples assume that we have available to use a cube of size 10 which is centered, and a cylinder of radius 5, height 10 which is translated 8 units in the x direction.

```
const aCube = cube({ size: 10, center: true });
const aCylinder = cylinder({ r: 5, h: 10, center: true }).translate([8,0,0]);
```

![assembly](https://github.com/jsxcad/JSxCAD/blob/master/doc/wiki/User-Guide/setup.svg)

##  Shape

Shape is the base class for all 3D shapes. You can use it to create a new shape.
```
const aShape = new Shape();
```

##  acos

**Brian is this just the math concept? Why do we export acos and not cos or sin...etc?**

##  assemble

Assemble lets us join our two shapes to form a single shape which can then be interacted with as a single unit
```
const assembled = assemble(aCube, aSphere);
```
![assembly](https://github.com/jsxcad/JSxCAD/blob/master/doc/wiki/User-Guide/setup.svg)

##  center

Center moves a shape to the center. Here we can see that the cylinder is moved back to the center with the cube.
```
const centered = aCylinder.center();
```
![center](https://github.com/jsxcad/JSxCAD/blob/master/doc/wiki/User-Guide/center.svg)

##  circle
Circle creates a 2D circle shape which can be extruded to create a 3D shape.
```
const aCircle = circle({r: 5})
```
![circle](https://github.com/jsxcad/JSxCAD/blob/master/doc/wiki/User-Guide/circle.svg)

##  crossSection
Cross section takes a cross section of the given shapes at the point where they intersect the xy plane.
```
const crossSection = assembled.crossSection();
```
![cross section](https://github.com/jsxcad/JSxCAD/blob/master/doc/wiki/User-Guide/crossSection.svg)

##  cos

**Oh I guess we do export cos?**

##  cube
Create a new cube.
```
const aCube = cube({ size: 10, center: true });
```
![cube](https://github.com/jsxcad/JSxCAD/blob/master/doc/wiki/User-Guide/cube.svg)

##  cylinder
Create a new cylinder.
```
const aCylinder = cylinder({ r: 5, h: 10, center: true })
```
![cylinder](https://github.com/jsxcad/JSxCAD/blob/master/doc/wiki/User-Guide/cylinder.svg)

##  difference
The difference function subtracts one shape from another. Note that the order of the operators is important here as it determines which shape is subtracted and which remains.
```
const theDifference = difference(aCube, aCylinder);
```
![difference](https://github.com/jsxcad/JSxCAD/blob/master/doc/wiki/User-Guide/difference.svg)

##  extrude
Extrude takes a 2D shape and extrudes it to be a 3D shape. Here we extrude a circle to form a cylinder.
```
circle({ r: 2 }).extrude({ height: 10 });
```
![extrude](https://github.com/jsxcad/JSxCAD/blob/master/doc/wiki/User-Guide/extrude.svg)

##  hull
The hull functions wraps any number of shapes into a single part as if it had been shrink wrapped. Note that here the cube has been moved forwards and to the left to make the effect more pronounced.
```
const aHull = hull(aCube.translate([-5, -5, 0]), aCylinder);
```
![hull](https://github.com/jsxcad/JSxCAD/blob/master/doc/wiki/User-Guide/hull.svg)

##  intersection
The intersection function returns the part of the shapes which intersect.
```
const anIntersection = intersection(aCube, aCylinder);
```
![intersection](https://github.com/jsxcad/JSxCAD/blob/master/doc/wiki/User-Guide/intersection.svg)

##  loadFont


##  log


##  max


##  measureBoundingBox


##  minkowski


##  polyhedron


##  readDst


##  readLDraw


##  readStl


##  rotate


##  rotateX


##  rotateY


##  rotateZ


##  scale


##  sin


##  sphere


##  sqrt


##  square


##  svgPath


##  tetrahedron


##  text


##  translate


##  union


##  writePdf


##  writeStl


##  writeSvg


##  writeSvgPhoto


##  writeThreejsPage