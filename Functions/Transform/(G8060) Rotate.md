# (G8060) Rotate

## Behavior

- **ROTATE** — Rotates `TARGET` by `angle` + `TARGET.rot.acc`.
- **SET** — Sets `TARGET`'s rotation to `angle`.

All angles are specified in **degrees**.

## Inputs

| Name    | ID    | Values                                             |
| ------- | ----- | -------------------------------------------------- |
| `angle` | T8060 | Any                                                |
| `mode`  | I8060 | 0 -> `ROTATE`<br>1 -> `SET`                        |
| `flags` | I8061 | 0 -> `No Obj Rotation`❌<br>1 -> `No Obj Rotation`✅ |

## Remap

| Name               | ID   | Values          | Description                              |
| ------------------ | ---- | --------------- | ---------------------------------------- |
| `TARGET`           | G1   | None            | Object to be rotated                     |
| `CENTER`           | G2   | None            | Rotation center                          |
| `TARGET.angle`     | T209 | Any             | Rotation angle of the object             |
| `TARGET.angle.acc` | T210 | (-0.001, 0.001) | Rotation angle accumulator of the object |
## Dependencies

- [(G8210) Wrap](<../Math/(G8210) Wrap.md>)