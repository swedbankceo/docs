# (G8000) Move

Moves `TARGET` by (`x` + `TARGET.x.acc`, `y` + `TARGET.y.acc`) in `MOVE` mode,
or sets its position to (`x`, `y`) in `SET` mode. `BLOCK` = 30.0.

## Inputs

| Parameter | ID | Allowed values |
| --- | --- | --- |
| `x` | T8000 | `[-83886.08; 83886.08]` |
| `y` | T8001 | `[-83886.08; 83886.08]` |

## Mode (`mode`, I8000)

| Value | Operation |
| ---: | --- |
| 0 | `MOVE` |
| 1 | `SET` |

## Target remap

| Target field | ID | Values | Description |
| --- | --- | --- | --- |
| `TARGET` | G1 | None | Object to be moved |
| `TARGET.x` | T201 | Any | X position of the object |
| `TARGET.y` | T202 | Any | Y position of the object |
| `TARGET.x.acc` | T203 | `[0, 0.01)` | X translation accumulator |
| `TARGET.y.acc` | T204 | `[0, 0.01)` | Y translation accumulator |

## Timing

The `silent` option moves the object in the same tick as the trigger call.
It is exclusive to Move.

## Dependencies

Uses [(G8200) Clamp](<../Math/(G8200) Clamp.md>).
