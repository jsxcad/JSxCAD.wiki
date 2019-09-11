```
assemble(
    ...numbers({ resolution: 1 },
               n => Triangle().rotateZ(0).move(1).rotateZ(n * 360)),
    ...numbers({ resolution: 1 },
               n => Triangle().rotateZ(180).move(2).rotateZ(n * 360)),
    )
  .extrude(1).withWireframe();
```