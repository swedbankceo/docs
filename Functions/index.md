# Geometry Dash Engine

Function reference for the Geometry Dash engine project.

Use the sidebar to browse by category, or search for a function name or ID.

## Math

### Core functions

- [(G8200) Clamp](<Math/(G8200) Clamp.md>): Constrains `in` using bounds `a` and `b`.
- [(G8210) Wrap](<Math/(G8210) Wrap.md>): Wraps `in` across the specified `range`.
- [(G8220) WrapAngle](<Math/(G8220) WrapAngle.md>): Wraps an angle into `[-180, 180)`.
- [(G8230) Sin](<Math/(G8230) Sin.md>): Calculates the sine of `in`.
- [(G8240) Cos](<Math/(G8240) Cos.md>): Calculates the cosine of `in`.
- [(G8250) Atan](<Math/(G8250) Atan.md>): Calculates the inverse tangent of `in`.
- [(G8260) Atan2](<Math/(G8260) Atan2.md>): Calculates an angle from `y` and `x`.
- [(G8270) Sqrt](<Math/(G8270) Sqrt.md>): Calculates the square root of `in`.
- [(G8280) RandomFloat](<Math/(G8280) RandomFloat.md>): Generates a random value from `min` and `max`.
- [(G8290) SmoothStep](<Math/(G8290) SmoothStep.md>): Calculates a smoothed value using `a`, `b`, and `x`.
- [(G8300) MinMax](<Math/(G8300) MinMax.md>): Returns the minimum and maximum of `a` and `b`.

## Transform

- [(G8000) Move](<Transform/(G8000) Move.md>): Moves a target or sets its position.
- [(G8030) Scale](<Transform/(G8030) Scale.md>): Scales a target or sets its scale.
- [(G8060) Rotate](<Transform/(G8060) Rotate.md>): Rotates a target or sets its angle.
- [(G8090) LookAt](<Transform/(G8090) LookAt.md>): Rotates a target to face a point.

### Update timing

Move can update the target in the same tick when the `silent` option is used.
The option applies only to Move. Scale and Rotate update the object's actual
scale or rotation on the next tick.
