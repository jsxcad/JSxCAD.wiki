[Open #flowers](https://jsxcad.js.org/preAlpha#flowers@https://raw.githubusercontent.com/wiki/jsxcad/JSxCAD/Project:-Flowers.md)
```
const pick = (shape, n) => {
  const color = ['red', 'blue', 'green'][Math.floor(Math.random() * 3)];
  return shape
           .as(color)
           .color(color);
}

const Petal =
    hull(Circle(5)
           .move(20),
         Circle(2)
           .move(10));
                   
const angles = (n, op) => numbers({ to: 360, by: 360 / n }, op); 

const flower = ({ n = 12 } = {}) =>
    assemble(
        ...angles(n, angle => Petal
                                .rotateZ(angle)
                                .op(pick)),
        Circle(9)
          .op(pick));
           
const Wreathe = ({ n = 6 } = {}) =>
    assemble(...numbers({ from: 0, to: 360, by: 360 * 2 / n },
                        angle => flower().translate(30).rotateZ(angle)),
             ...numbers({ from: 360 / n, to: 360, by: 360 * 2 / n },
                        angle => flower().translate(30).rotateZ(angle)));

const w = Wreathe();

assemble(
    w.outline(),
    w.extrude(10)
     .above());
```