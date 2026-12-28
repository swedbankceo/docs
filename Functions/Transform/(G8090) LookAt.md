# (G8090) LookAt

Rotates `TARGET` to face the point (`x`, `y`). If the target is already at that
point, `TARGET.angle` is set to 0.

## Inputs

| Parameter | ID | Allowed values |
| --- | --- | --- |
| `x` | T8090 | `[-83886.08; 83886.08]` |
| `y` | T8091 | `[-83886.08; 83886.08]` |

## Target remap

| Target field | ID | Values | Description |
| --- | --- | --- | --- |
| `TARGET` | G1 | None | Object to be rotated |
| `CENTER` | G2 | None | Rotation center |
| `TARGET.x` | T201 | Any | X position of the object |
| `TARGET.y` | T202 | Any | Y position of the object |
| `TARGET.angle` | T209 | Any | Rotation angle of the object |

## Update timing

The object's actual rotation updates on the next tick.

## Dependencies

Uses [(G8060) Rotate](<(G8060) Rotate.md>) and
[(G8260) Atan2](<../Math/(G8260) Atan2.md>).
