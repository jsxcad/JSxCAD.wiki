[Open #flowers](https://jsxcad.js.org/preAlpha#flowers@https://raw.githubusercontent.com/wiki/jsxcad/JSxCAD/Project:-Flowers.md)
```
const pick = (shape, n) => {
  const color = ['red', 'blue', 'green'][Math.floor(Math.random() * 3)];
  return shape.as(color).color(color);
}

const petal = hull(circle(5).translate(20),
                   circle(2).translate(10));
                   
const angles = (n) => numbers({ to: 360, by: 360 / n }); 

const flower = ({ n = 12 } = {}) =>
  assemble(...angles(n).map(angle => petal.rotateZ(angle).op(pick)),
           circle(9).op(pick));
           
const wreathe = ({ n = 6 } = {}) =>
  assemble(...numbers({ from: 0, to: 360, by: 360 * 2 / n })
                .map(angle => flower().translate(30).rotateZ(angle)),
           ...numbers({ from: 360 / n, to: 360, by: 360 * 2 / n })
                .map(angle => flower().translate(30).rotateZ(angle))
                );

const w = wreathe();

assemble(w.outline(),
         w.extrude(10).above());
```