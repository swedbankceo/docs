# (G8090) LookAt

## Behavior

Rotates `TARGET` to face point (`x`, `y`).

> If `TARGET`'s position is equal to (`x`, `y`), then `TARGET.angle` is set to 0.

## Inputs

| Name | ID    | Values                  |
| ---- | ----- | ----------------------- |
| x    | T8090 | \[-83886.08; 83886.08\] |
| y    | T8091 | \[-83886.08; 83886.08\] |

## Remap

| Name               | ID   | Values          | Description                              |
| ------------------ | ---- | --------------- | ---------------------------------------- |
| `TARGET`           | G1   | None            | Object to be rotated                     |
| `CENTER`           | G2   | None            | Rotation center                          |
| `TARGET.x`         | T201 | Any             | X position of the object                 |
| `TARGET.y`         | T202 | Any             | Y position of the object                 |
| `TARGET.angle`     | T209 | Any             | Rotation angle of the object             |
## Dependencies

- [(G8060) Rotate](<(G8060) Rotate.md>)
- [(G8260) Atan2](<../Math/(G8260) Atan2.md>)