[Open #battery-holder](https://jsxcad.js.org/preAlpha/#battery-holder@https://raw.githubusercontent.com/wiki/jsxcad/JSxCAD/Project:-Battery-Holder.md)
```
const battery = () => {
  const diameter = 18.5;
  const height = 66;
  return cylinder({ apothem: diameter / 2, height })
           .rotateY(90)
           .as('battery');
}

const bracket = () => {
  return assemble(
    cube(8 - 0.2, 32 - 0.2, 3.2 * 7 - 0.2),
    lego.studSheet({ width: 8, length: 32, height: 3.2 })
          .translate(0, 0, 3.2 * 7 / 2),
    lego.socketSheet({ width: 8, length: 32, height: 3.2 })
          .drop('void').translate(0, 0, -3.2 * 7 / 2));
}

const assembly = assemble(
  bracket().translate(-72 / 2).as('end'),
  bracket().translate(72 / 2).as('start'),
  bracket().as('middle'),
  battery());

await assembly.keep('middle')
        .material('metal')
        .color('beige')
        .center()
        .writeStl('bracket.stl');
        
await assemble(
  intersection(cube(4, 32, 32), battery()),
  cube(4, 4, 2).translate(0, 0, -2).drop(),
  cube(4, 4, 2).translate(0, 0, 2).drop(),
  cylinder(0.5, 4).rotateY(90).drop()
  )
  .material('paper')
  .color('beige')
  .rotateY(90)
  .writeStl('plug.stl');
```