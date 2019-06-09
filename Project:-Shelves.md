[Open Project](https://jsxcad.js.org/preAlpha/#shelves@https://raw.githubusercontent.com/wiki/jsxcad/JSxCAD/Project:-Shelves.md)
```
const width = 285;
const depth = 220;
const height = 390;

const shelf = square(width, depth)
                .extrude(4.7).back()
                .material('wood').color('beige')
                .as('shelf');

const beam = square(10, height)
               .extrude(4.7).rotateX(90)
               .material('wood').color('bisque')
               .as('beam');

const supports = assemble(
  beam.left().translate(width / 2 - 10, 30),
  beam.right().translate(width / -2 + 10, 30),
  beam.left().translate(width / 2 - 10, depth - 30)
      .as('beam', 'reference beam'),
  beam.right().translate(width / -2 + 10, depth - 30));
  
const beams = assemble(
  beam.left().translate(width / 2, 30),
  beam.right().translate(width / - 2, 30),
  beam.left().translate(width / 2, depth - 30)
      .as('beam', 'reference beam'),
  beam.right().translate(width / - 2, depth - 30));
  
const stuff = assemble(cube(50).rotateZ(12)
                         .material('metal').color('orange'),
                       cylinder(10, 60)
                         .material('glass').color('green')
                         .translate(80));
  
const shelves = assemble(
  shelf.translate(0, 0, height / 6)
       .as('shelf', 'reference shelf'),
  stuff.material('metal')
       .translate(0, 100)
       .as('stuff')
       .above(shelf.translate(0, 0, -height / 6)));
  
const design = assemble(
  cube(width + 20, depth + 20, height + 20)
    .back().material('metal').color('sandybrown')
    .as('cabinet'),
  cube(width, depth, height).back().drop(),
  supports,
  shelves,
  beams).above();

design.keep('reference beam').rotateX(90).center().section().outline()
      .writePdf('beam.pdf');

design.keep('reference shelf').center().section().outline()
      .writePdf('shelf.pdf');

return design;
```