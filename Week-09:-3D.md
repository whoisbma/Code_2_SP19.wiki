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

## 3D in Processing

Basically everything we've been doing in two dimensions in Processing can be applied to three dimensions. A point can have a z position, so can a line. 

```
// 2d point
point(100, 100);
// 3d point
point(100, 100, 100);
// 2d line
line(0, 0, 50, 50);
// 3d line
line(0, 0, 0, 50, 50, 0);
```

We can use translation to place 3d primitives that don't take positional arguments like `box` and `sphere`.

https://processing.org/tutorials/p3d/

