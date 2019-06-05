[Open Project](https://jsxcad.js.org/preAlpha/#cup-example@https://raw.githubusercontent.com/wiki/jsxcad/JSxCAD/Project:-Cup.md)

# Cup

Positioning the cubes under the origin means they have a common top.

Dropping the inner cube produces a void.

```
const bowl = assemble(cube(50).below(),
                      cube(48).below().drop())
```

Now we can position the bowl on top of a sphere which has been cut in half.

```
bowl.above(sphere.cut()[0]);
```