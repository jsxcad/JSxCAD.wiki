```
assemble(
    Triangle().rotateZ(0).move(1).rotateZ(0 * 360).as('a'),
    Triangle().rotateZ(180).move(2).rotateZ(0 * 360).as('b'),
    Triangle().rotateZ(180).move(2).rotateZ(1 * 360).as('b'))
  .extrude(1).withWireframe();
```