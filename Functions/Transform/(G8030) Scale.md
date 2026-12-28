# (G8030) Scale

## Behavior

- **SCALE** — Scales `TARGET` by (`x` \* `TARGET.acc.x`, `y` \* `TARGET.acc.y`).
- **SET** — Sets `TARGET`'s scale to (`x`, `y`).

## Inputs

| Name    | ID    | Values                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| ------- | ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `x`     | T8030 | (-3593.591; -0.000278) U (0.000278; 3593.591)                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `y`     | T8031 | (-3593.591; -0.000278) U (0.000278; 3593.591)                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `mode`  | I8030 | 0 -> `SCALE`<br>1 -> `SET`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `flags` | I8031 | 0 -> `Only Move`❌; `Relative Scale`❌; `Relative Rotation`❌<br>1 -> `Only Move`❌; `Relative Scale`❌; `Relative Rotation`✅<br>2 -> `Only Move`❌; `Relative Scale`✅; `Relative Rotation`❌<br>3 -> `Only Move`❌; `Relative Scale`✅; `Relative Rotation`✅<br>4 -> `Only Move`✅; `Relative Scale`❌; `Relative Rotation`❌<br>5 -> `Only Move`✅; `Relative Scale`❌; `Relative Rotation`✅<br>6 -> `Only Move`✅; `Relative Scale`✅; `Relative Rotation`❌<br>7 -> `Only Move`✅; `Relative Scale`✅; `Relative Rotation`✅ |

## Remap

| Name                 | ID   | Values                                        | Description                       |
| -------------------- | ---- | --------------------------------------------- | --------------------------------- |
| `TARGET`             | G1   | None                                          | The object to be scaled           |
| `CENTER`             | G2   | None                                          | Scaling center                    |
| `TARGET.scale.x`     | T205 | (-3593.591; -0.000278) U (0.000278; 3593.591) | X scale of the object             |
| `TARGET.scale.y`     | T206 | (-3593.591; -0.000278) U (0.000278; 3593.591) | Y scale of the object             |
| `TARGET.scale.x.acc` | T207 | (0.999001, 1.001)                             | X scale accumulator of the object |
| `TARGET.scale.y.acc` | T208 | (0.999001, 1.001)                             | Y scale accumulator of the object |
## Dependencies

- [(G8200) Clamp](<../Math/(G8200) Clamp.md>)