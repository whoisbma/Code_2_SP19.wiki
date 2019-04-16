## Topics: 

* homework review
* P3D renderer - `size(600, 600, P3D)`
* 2d drawing functions in 3D (i.e. `rect()`, `ellipse()`)
* 2d drawing functions that take a z parameter (i.e. `line()`, `point()`)
* drawing lines and polygons with `beginShape()`, `vertex()`, `endShape()`
* 3D primitives `box()`, `sphere()` with `sphereDetail()`
* very quick look at textures, lighting, cameras in 3D 
* perlin noise - 1D, 2D, 3D
* getting ready for finals

## Drawing in 3D in Processing

Basically everything we've been doing in two dimensions in Processing can be applied to three dimensions. A point can have a z position, so can a line. 

```
point(100, 100);          // 2d point
point(100, 100, 100);     // 3d point
line(0, 0, 50, 50);       // 2d line
line(0, 0, 0, 50, 50, 0); // 3d line
```

Rect and Ellipse don't take z position values as arguments, however. Neither do 3d primitives like `box` and `sphere`. We can use translation to place them where we like:

```
translate(100, 50, -200); // translate in 3 dimensions
box(100);                 // draw a box 100 units wide
```

More sophisticated models could be read into memory by Processing, for example OBJs, or created manually or programmatically using `beginShape()`, `vertex()`, and `endShape()`. There are a number of inherent complexities with how some of this works, so please go through the reference and its associated elements: https://processing.org/reference/beginShape_.html

The Processing P3D tutorial covers everything we went over in class, please go over it in detail: https://processing.org/tutorials/p3d/



