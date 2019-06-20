[Open #fillet-pot](https://jsxcad.js.org/preAlpha/#fillet-pot@https://raw.githubusercontent.com/wiki/jsxcad/JSxCAD/Project:-Fillet-Pot.md)
```
const tool = hull(point(0).translate(0, 0, -5),
                  square(10).translate(0, 0, 1));

const exterior = hull(circle({ radius: 25, sides: 8 }),
                      circle({ radius: 35, sides: 8 })
                        .translate(0, 0, 30))
                   .fillet(tool);
                      
const interior = hull(circle({ radius: 20, sides: 8 })
                        .translate(0, 0, 10),
                      circle({ radius: 30, sides: 8 })
                        .translate(0, 0, 30));
                        
const drain = hull(circle(5),
                   circle(5).translate(0, 0, 10));

assemble(exterior, interior.drop()).writeStl('pot.stl');
assemble(exterior, interior.drop(), drain.drop()).writeStl('pot-drain.stl');
```