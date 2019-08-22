[Open #plan](https://jsxcad.js.org/preAlpha/#plan@https://raw.githubusercontent.com/wiki/jsxcad/JSxCAD/Project:-Plan.md)
```
const a = [10, 10, 0];
const b = [5, 12, 0];
const c = [0, 0, 0];

assemble(
    Sphere().as('A').material('wood').move(a),
    Cube().as('B').material('wood').move(b),
    Cylinder().as('C').material('brick').move(c),
    Polygon(a, b, c).outline(),
    plan({ plan: { label: "A" }, marks: [a] }),
    plan({ plan: { label: "B" }, marks: [b] }),
    plan({ plan: { label: "C" }, marks: [c] }),
    );
```