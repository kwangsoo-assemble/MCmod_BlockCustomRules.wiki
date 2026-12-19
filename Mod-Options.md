# Mod options and settings screen

## Mod options `config/block_custom_rules.json`

```json
{
  "format": 1,
  "options": { "sway_blend_seconds": 0.25, "problem_toast": false },
  "rules": [
    { "target": "minecraft:petrified_oak_slab", "cull_pass": true }
  ]
}
```

- It has the same format as a pack rule file, and it is the top layer (see [Rule files](Rule-Files)).
- Only `options` is extra.
- `sway_blend_seconds` is the time for the lean to reach its target (0 to 5 s, 0 = instant).
- `problem_toast` shows a toast on join when rule files have problems (off by default).
- If the file cannot be read (a hand edit went wrong), it is not overwritten.
  The previous settings stay in use.
- `/bcr reload` reloads this file (see [Commands](Commands)).

## Settings screen (Mod Menu)

- Five tabs: rules, sound categories, layers, mix, entities.
- Top: edit the mod option lines.
  You can set target, sway, draw mode, culling, sound category and ↑↓ order.
  Invalid text turns red at once.
- Bottom: browse the pack layers.
  The upper pack wins.
  `[+]` expands conditions, covered fields and reasons.
  Single-block lines can be "copied to mod options".
- It also opens from the title screen.
  There, tag and biome conditions show as "not joined".
