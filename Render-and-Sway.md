# Render and sway

Texture draw mode, face culling and sway are set with these `rules` fields.
See [Rule files](Rule-Files) for where to write them.

| Field | Effect |
|---|---|
| `render` | `default` (vanilla or shader pack as is), `solid` (fills transparent pixels), `cutout` (transparent pixels cut out, no translucency, no mipmaps), `translucent` (blends alpha as is) |
| `cull_pass` | When on, the block does not hide the faces of its neighbours. So you can see past translucent bricks. Faces between two of the same block use the normal check. |
| `sway` | 0 to 5. When an entity enters the block cell, the block leans away. It slowly stands back up when the entity leaves. Strength 1.0 is about 0.27 blocks per 1 block of height (about 15°). |

## Draw mode

- The draw mode applies to vanilla and Sodium chunks, held and dropped block items, block displays, and moving blocks (pistons and falling blocks).
- Shape, collision and light do not change.
- It wins over the `layer.*` entries of a shader pack in `block.properties`.

## Sway

- Sway starts as soon as the hitbox of an entity touches the block cell.
- The push of several entities adds up.
- Spectators and zero-width hitboxes do not push.
- Two-tall blocks (tall grass, large fern, tall flowers, tall seagrass, pitcher plant) lean as one stem around the bottom of the lower half.
- Sway bends vertices inside the terrain mesh.
  Shader pack waving and shadows are added on top.
- `sway_blend_seconds` in the [mod options](Mod-Options) sets how fast the lean reaches its target.
