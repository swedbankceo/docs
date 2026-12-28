# (G8060) Rotate

Rotates `TARGET` by `angle` plus its rotation accumulator in `ROTATE` mode, or
sets its angle to `angle` in `SET` mode. All angles are specified in degrees.

## Inputs

| Parameter | ID | Allowed values |
| --- | --- | --- |
| `angle` | T8060 | Any |

## Mode (`mode`, I8060)

| Value | Operation |
| ---: | --- |
| 0 | `ROTATE` |
| 1 | `SET` |

## Flags (`flags`, I8061)

| Value | No Obj Rotation |
| ---: | :---: |
| 0 | No |
| 1 | Yes |

## Target remap

| Target field | ID | Values | Description |
| --- | --- | --- | --- |
| `TARGET` | G1 | None | Object to be rotated |
| `CENTER` | G2 | None | Rotation center |
| `TARGET.angle` | T209 | Any | Rotation angle of the object |
| `TARGET.angle.acc` | T210 | `(-0.001, 0.001)` | Rotation angle accumulator |

## Update timing

The object's actual rotation updates on the next tick.

## Dependencies

Uses [(G8210) Wrap](<../Math/(G8210) Wrap.md>).
