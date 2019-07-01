[Open #magnet-ring](https://jsxcad.js.org/preAlpha/#magnet-ring@https://raw.githubusercontent.com/wiki/jsxcad/JSxCAD/Project:-Magnet-Ring.md)
```
const ring = ({ radius }) =>
  assemble(torus({ radius, thickness: 1.5, segments: 12, sides: 12 }),
           assemble(
             cylinder(8/2, 4).rotateY(90),
             cylinder(6/2, 4).rotateY(90).translate(1).drop())
             .translate(radius));
             
ring({ radius: 15/2 }).writeStl('ring_15.stl')
```