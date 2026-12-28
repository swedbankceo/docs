# (G8000) Move

## Behavior

`BLOCK` = 30.0

- **MOVE** — Moves `TARGET` by (`x` + `TARGET.x.acc`, `y` + `TARGET.y.acc`).
- **SET** — Sets `TARGET` position to (`x`, `y`).

## Inputs

| Name   | ID    | Values                    |
| ------ | ----- | ------------------------- |
| `x`    | T8000 | \[-83886.08; 83886.08\]   |
| `y`    | T8001 | \[-83886.08; 83886.08\]   |
| `mode` | I8000 | 0 -> `MOVE`<br>1 -> `SET` |

## Remap

| Name           | ID   | Values      | Description                             |
| -------------- | ---- | ----------- | --------------------------------------- |
| `TARGET`       | G1   | None        | Object to be moved                      |
| `TARGET.x`     | T201 | Any         | X position of the object                |
| `TARGET.y`     | T202 | Any         | Y position of the object                |
| `TARGET.x.acc` | T203 | \[0, 0.01\) | X translation accumulator of the object |
| `TARGET.y.acc` | T204 | \[0, 0.01\) | Y translation accumulator of the object |
## Dependencies

- [(G8200) Clamp](<../Math/(G8200) Clamp.md>)