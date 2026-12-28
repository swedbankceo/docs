# (G8030) Scale

Scales `TARGET` by (`x` * `TARGET.acc.x`, `y` * `TARGET.acc.y`) in `SCALE`
mode, or sets its scale to (`x`, `y`) in `SET` mode.

## Inputs

| Parameter | ID | Allowed values |
| --- | --- | --- |
| `x` | T8030 | `(-3593.591, -0.000278) or (0.000278, 3593.591)` |
| `y` | T8031 | `(-3593.591, -0.000278) or (0.000278, 3593.591)` |

## Mode (`mode`, I8030)

| Value | Operation |
| ---: | --- |
| 0 | `SCALE` |
| 1 | `SET` |

## Flags (`flags`, I8031)

| Value | Only Move | Relative Scale | Relative Rotation |
| ---: | :---: | :---: | :---: |
| 0 | No | No | No |
| 1 | No | No | Yes |
| 2 | No | Yes | No |
| 3 | No | Yes | Yes |
| 4 | Yes | No | No |
| 5 | Yes | No | Yes |
| 6 | Yes | Yes | No |
| 7 | Yes | Yes | Yes |

## Target remap

| Target field | ID | Values | Description |
| --- | --- | --- | --- |
| `TARGET` | G1 | None | Object to be scaled |
| `CENTER` | G2 | None | Scaling center |
| `TARGET.scale.x` | T205 | `(-3593.591, -0.000278) or (0.000278, 3593.591)` | X scale |
| `TARGET.scale.y` | T206 | `(-3593.591, -0.000278) or (0.000278, 3593.591)` | Y scale |
| `TARGET.scale.x.acc` | T207 | `(0.999001, 1.001)` | X scale accumulator |
| `TARGET.scale.y.acc` | T208 | `(0.999001, 1.001)` | Y scale accumulator |

## Update timing

Scale values update immediately; the object's actual scale updates on the next
tick.

## Dependencies

Uses [(G8200) Clamp](<../Math/(G8200) Clamp.md>).
