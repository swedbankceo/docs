# Geometry Dash Engine

Function reference for the Geometry Dash engine project.

Browse by category using the navigation or search for a function ID or name.

## Math

| Function | Inputs | Outputs |
| --- | --- | --- |
| [(G8200) Clamp](<Math/(G8200) Clamp.md>) | `in`, `a`, `b` | `out` |
| [(G8210) Wrap](<Math/(G8210) Wrap.md>) | `in`, `range` | `out` |
| [(G8220) WrapAngle](<Math/(G8220) WrapAngle.md>) | `in` | `out` |
| [(G8230) Sin](<Math/(G8230) Sin.md>) | `in` | `out` |
| [(G8240) Cos](<Math/(G8240) Cos.md>) | `in` | `out` |
| [(G8250) Atan](<Math/(G8250) Atan.md>) | `in` | `out` |
| [(G8260) Atan2](<Math/(G8260) Atan2.md>) | `y`, `x` | `out` |
| [(G8270) Sqrt](<Math/(G8270) Sqrt.md>) | `in` | `out` |
| [(G8280) RandomFloat](<Math/(G8280) RandomFloat.md>) | `min`, `max` | `out` |
| [(G8290) SmoothStep](<Math/(G8290) SmoothStep.md>) | `a`, `b`, `x` | `out` |
| [(G8300) MinMax](<Math/(G8300) MinMax.md>) | `a`, `b` | `min`, `max` |

## Transform

| Function | Inputs | Remap | Update time | Dependencies |
| --- | --- | --- | --- | --- |
| [(G8000) Move](<Transform/(G8000) Move.md>) | `x` - T8000<br>`y` - T8001<br>`mode` - I8000 | `TARGET` - G1<br>`TARGET.x` - T200<br>`TARGET.y` - T201<br>`TARGET.x.acc` - T202<br>`TARGET.y.acc` - T203 | 0 ticks | [(G8200) Clamp](<Math/(G8200) Clamp.md>) |
| [(G8030) Scale](<Transform/(G8030) Scale.md>) | `x` - T8030<br>`y` - T8031<br>`mode` - I8030<br>`flags` - I8031 | `TARGET` - G1<br>`CENTER` - G2<br>`TARGET.scale.x` - T204<br>`TARGET.scale.y` - T205<br>`TARGET.scale.x.acc` - T206<br>`TARGET.scale.y.acc` - T207 | 0 ticks to update values<br>1 tick to update scale | [(G8200) Clamp](<Math/(G8200) Clamp.md>) |
| [(G8060) Rotate](<Transform/(G8060) Rotate.md>) | `angle` - T8060<br>`mode` - I8060<br>`flags` - I8061 | `TARGET` - G1<br>`CENTER` - G2<br>`TARGET.angle` - T208<br>`TARGET.angle.acc` - T209 | 0 ticks to update values<br>1 tick to update rotation | [(G8210) Wrap](<Math/(G8210) Wrap.md>) |
| [(G8090) LookAt](<Transform/(G8090) LookAt.md>) | `x` - T8090<br>`y` - T8091 | `TARGET` - G1<br>`CENTER` - G2<br>`TARGET.x` - T200<br>`TARGET.y` - T201<br>`TARGET.angle` - T208 | 0 ticks to update values<br>1 tick to update rotation | [(G8060) Rotate](<Transform/(G8060) Rotate.md>), [(G8260) Atan2](<Math/(G8260) Atan2.md>) |

> The `silent` option moves an object in the same tick as the trigger call.
> It is exclusive to Move; Rotate and Scale update the object's actual
> rotation or scale on the next tick.
