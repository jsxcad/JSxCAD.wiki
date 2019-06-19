[Open #lego-terminal](https://jsxcad.js.org/preAlpha#lego-terminal@https://raw.githubusercontent.com/wiki/jsxcad/JSxCAD/Project:-Lego-Terminal.md)
```
const block = ({ studWidth = 1, studLength = 2, plateHeight = 3 } = {}) => {
  const height = plateHeight * 3.2;
  const width = studWidth * 8;
  const length = studLength * 8;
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
  return assemble(
    cube(width - 0.2, length - 0.2, height - 0.2)
      .above()
      .material('glass')
      .as('body'),
    lego.studSheet({ width, length, height: 3.2 })
      .above()
      .translate(0, 0, height - 3.2)
      .material('glass')
      .as('studs'),
    lego.socketSheet({ width, length, height: 1, stud: { height: 3 } })
      .above()
      .material('glass')
      .as('sockets'),
    wire1.as('wire'),
    wire2.as('wire'));
}

block().writeThreejsPage('connector.html');

block().drop('wire').writeStl('connector.stl');
block().drop('wire').scale([1, -1, 1]).writeStl('connector2.stl');
```