[Open Project](https://jsxcad.js.org/preAlpha/#shelves@https://raw.githubusercontent.com/wiki/jsxcad/JSxCAD/Project:-Shelves.md)
```
const width = 285;
const depth = 220;
const height = 390;

const shelf = square(width, depth).extrude(4.7).back().material('paper').color('beige').as('shelf');

const beam = square(10, height).extrude(4.7).rotateX(90).material('paper').color('red').as('beam');
const support = square(10, height).extrude(4.7).rotateX(90).material('paper').color('red').as('beam');

const design = assemble(
  cube(width + 20, depth + 20, height + 20).back().material('glass'),
  cube(width, depth, height).back().drop(),
  support.left().translate(width / 2 - 10, 30),
  support.right().translate(width / -2 + 10, 30),
  support.left().translate(width / 2 - 10, depth - 30).as('reference_beam'),
  support.right().translate(width / -2 + 10, depth - 30),
  shelf.translate(0, 0, height / 6).as('reference_shelf'),
  shelf.translate(0, 0, -height / 6),
  beam.left().translate(width / 2, 30),
  beam.right().translate(width / - 2, 30),
  beam.left().translate(width / 2, depth - 30).as('reference_beam'),
  beam.right().translate(width / - 2, depth - 30),
  ).above();

design.keep('reference_beam').rotateX(90).center().section().writePdf('beam.pdf');

design.keep('reference_shelf').center().section().writePdf('shelf.pdf');

return design;
```