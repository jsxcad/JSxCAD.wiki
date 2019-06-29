[Open #lego-toggle-switch](https://jsxcad.js.org/preAlpha/#lego-toggle-switch@https://raw.githubusercontent.com/wiki/jsxcad/JSxCAD/Project:-Lego-Toggle-Switch.md)
```
const block = ({ studWidth = 1, studLength = 2, plateHeight = 3, doLego = true, doWire = true } = {}) => {
  const height = plateHeight * 3.2;
  const width = studWidth * 8;
  const length = studLength * 8;
  let wire;
  let studs;
  if (doWire) {
    const point = cube({ diameter: 1 + 0.5 });
    const wire1 = chainHull(point.translate(4, 6, 4),
                            point.translate(-3.5, 6, 4),
                            point.scale([1, 1, 1.5]).translate(-3.5, 6, 8),
                            point.scale([1, 1, 1.5]).translate(3.5, 6, 8),
                            point.translate(3.5, 6, 6));
    const wire2 = chainHull(point.translate(4, -2, 4),
                            point.translate(-3.5, -2, 4),
                            point.scale([1, 1, 1.5]).translate(-3.5, -2, 8),
                            point.scale([1, 1, 1.5]).translate(3.5, -2, 8),
                            point.translate(3.5, -2, 6));
    wire = assemble(wire1, wire2).as('wire');
  }
  if (doLego) {
    studs = assemble(
      lego.studSheet({ width, length, height: 3.2 })
        .above()
        .translate(0, 0, height - 3.2)
        .material('glass')
        .as('studs'),
      lego.socketSheet({ width, length, height: 1, stud: { height: 3 } })
        .above()
        .material('glass')
        .as('sockets'));
  }
  return assemble(
    cube(width - 0.2, length - 0.2, height - 0.2)
      .above()
      .material('glass')
      .as('body'),
    studs,
    wire);
}


assemble(cube(16 + 0.2, 16 - 0.2, 3.2).below(),
         block({ doWire: true, doLego: true })
           .scale([-1, 1, 1])
           .translate(12, 0, -3.2 * 3),
         block({ doWire: true, doLego: true })
           .rotateZ(0)
           .translate(-12, 0, -3.2 * 3),
         cube(3, 16, 6 - 1.6).below().translate(0, 0, -3.2),
         cube(7.2, 7.2, 6.2).below().drop())
  .drop('wire');
```