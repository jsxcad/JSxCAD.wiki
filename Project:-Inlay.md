[Open #inlay-text](https://jsxcad.js.org/preAlpha#inlay-text@https://raw.githubusercontent.com/wiki/jsxcad/JSxCAD/Project:-Inlay.md)
```
const greatVibes =
  await readFont(
    {
      path: 'ttf/greatVibes3',
      sources: [{ url: 'https://jsxcad.js.org/ttf/GreatVibes-Regular.ttf' }]
    });

const design =
  assemble(cube(20, 10, 2)
             .below()
             .color('azure')
             .as('cube'),
           greatVibes({}, "Hello")
             .extrude(1)
             .center().below()
             .color('blue')
             .as('inlay'));

return design;
```