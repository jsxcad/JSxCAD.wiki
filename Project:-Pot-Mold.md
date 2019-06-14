[Open #pot-mold](https://jsxcad.js.org/preAlpha#pot-mold@https://raw.githubusercontent.com/wiki/jsxcad/JSxCAD/Project:-Pot-Mold.md)
```
const exterior = hull(circle(50),
                      circle(70).translate(0, 0, 100));

const pot = hull(circle(40).translate(0, 0, 15),
                 circle(60).translate(0, 0, 100));

const interior = chainHull(circle(15),
                           circle(15).translate(0, 0, 25),
                           circle(30).translate(0, 0, 30),
                           circle(50).translate(0, 0, 100));

const mold = assemble(exterior.as('exterior'),
                      torus({ radius: 62,
                              thickness: 5,
                              sides: 4,
                              rotation: 45 })
                        .translate(0, 0, 50)
                        .as('groove'),
                      pot.as('pot'),
                      interior.as('interior'));

assemble(mold.keep('exterior'),
         square(160, 160)
           .left()
           .extrude(100)
           .drop())
  .scale(0.5)
  .writeStl('exterior_half.stl');
  
mold.keep('interior')
  .scale(0.5)
  .rotateY(180)
  .above()
  .writeStl('interior.stl');
  
return mold;
```