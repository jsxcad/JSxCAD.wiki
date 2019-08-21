[Open #fillet-pot](https://jsxcad.js.org/preAlpha/#fillet-pot@https://raw.githubusercontent.com/wiki/jsxcad/JSxCAD/Project:-Fillet-Pot.md)
```
const tool =
    hull(Point(0)
           .move(0, 0, -2),
         Square(4)
           .move(0, 0, 1));

const exterior =
    hull(Circle({ radius: 25, sides: 8 }),
         Circle({ radius: 35, sides: 8 })
           .move(0, 0, 30))
      .fillet(tool);
                      
const interior =
    hull(Circle({ radius: 20, sides: 8 })
           .move(0, 0, 10),
         Circle({ radius: 30, sides: 8 })
           .move(0, 0, 30));
                        
const drain =
    hull(Circle(5),
         Circle(5)
           .move(0, 0, 10));

assemble(
    exterior,
    interior.drop())
  .writeStl('pot.stl');

assemble(
    exterior,
    interior
      .drop(),
    drain
      .drop())
  .writeStl('pot-drain.stl');
```