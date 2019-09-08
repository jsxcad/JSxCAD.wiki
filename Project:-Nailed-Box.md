[Open #nailed-box](https://jsxcad.js.org/preAlpha/#nailed-box@https://raw.githubusercontent.com/wiki/jsxcad/JSxCAD/Project:-Nailed-Box.md)
```
const Wall = () => {
  const offset = 47.6;
  return assemble(
      Board(100, 100, 4.7).below(),
      Nail(1 / 2, 20).move(offset, offset),
      Nail(1 / 2, 20).move(-offset, offset),
      Nail(1 / 2, 20).move(-offset, -offset),
      Nail(1 / 2, 20).move(offset, -offset),
      )
}

assemble(
    Board(100, 100, 4.7)
      .move(0, 0, 4.7 / 2)
      .as('base'),
    Board(100, 100, 4.7)
      .move(0, 0, 100 - 4.7 / 2)
      .as('top'),
    Wall()
      .rotateX(-90)
      .move(0, 100 / 2, 100 / 2)
      .as('right'),
    Wall()
      .rotateX(90)
      .move(0, 100 / -2, 100 / 2)
      .as('left'),
    )
  .withWireframe();
```