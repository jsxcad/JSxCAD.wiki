[Open #inlay-text](https://jsxcad.js.org/preAlpha#inlay-text@https://raw.githubusercontent.com/wiki/jsxcad/JSxCAD/Project:-Inlay.md)
```
source('ttf/greatVibes', 'https://jsxcad.js.org/ttf/GreatVibes-Regular.ttf');

const GreatVibes = await readFont('ttf/greatVibes');

const design =
    assemble(
        Cube(20, 10, 2)
          .below()
          .material('wood')
          .as('cube'),
        GreatVibes({}, "Hello")
          .extrude(1)
          .center()
          .below()
          .material('sheet-metal')
          .as('inlay'));

return design;
```