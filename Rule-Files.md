# Rule files

## Locations and layers

| Layer (bottom → top) | Location |
|---|---|
| Server tags | groups (`#tag`) only |
| Resource packs | `assets/<namespace>/block_custom_rules/*.json`. Packs go in pack order, and the upper pack wins. Files inside a pack go by name. |
| Mod options | `config/block_custom_rules.json` (see [Mod options](Mod-Options)) |

- Rules reload when packs are toggled, on F3 + T, on server `/reload`, and on join.
- Every field keeps its source (layer, pack, file, JSON path).
  So commands and the settings screen can show which line won.

## Format

```json
{
  "format": 1,
  "groups": { "mypack:soft": { "values": ["minecraft:white_wool", "#minecraft:wool_carpets"] } },
  "rules": [
    { "target": "#mypack:soft", "sound_category": "mypack:cloth" },
    { "target": "minecraft:cobweb", "sway": 1.0, "sound_category": "minecraft:chain" },
    { "target": "minecraft:bricks", "render": "translucent", "cull_pass": true },
    { "target": { "blocks": "minecraft:wheat", "state": { "age": { "min": 4, "max": 7 } } }, "sway": 1.5 }
  ],
  "interact": [
    { "target": "minecraft:sweet_berry_bush", "predict": false },
    { "target": "#minecraft:doors", "location": { "position": { "x": { "min": 100, "max": 140 } } }, "predict": false }
  ],
  "sound": {
    "defaults": { "volume": [0.9, 1.0], "pitch": [0.95, 1.05] },
    "categories": { "mypack:cloth": { "parent": "minecraft:wool" } },
    "actions": { "run_sneak": { "parent": "run" } },
    "layers": {
      "mypack:block.cloth.land": [
        { "sound": "mypack:cloth_soft", "volume": [0.6, 0.8] },
        { "include": "mypack:block.cloth.step", "delay_ms": 50, "chance": 0.5 }
      ]
    },
    "mix": [
      { "when": { "entity": "minecraft:player" }, "volume": { "*": 0.7, "through": 0.35 } },
      { "when": { "footwear": true }, "volume": { "through": 0 } },
      { "when": { "weather": { "raining": true }, "location": { "can_see_sky": true } }, "add": ["mypack:wet"] }
    ],
    "entities": [ { "target": "minecraft:cow", "locomotion": "quadruped", "size_scaling": true } ]
  }
}
```

## Order: only two kinds

| Kind | Fields | Order |
|---|---|---|
| List fields | `rules`, `interact`, `mix`, `entities` | Per value field, the later line and the upper layer win. A field you leave out means no rule. `"default"` resets. |
| Named fields | `groups`, `categories`, `actions`, `layers`, `defaults` | For the same name, the upper layer or the later file replaces it entirely. Only `groups` can append, with `"replace": false`. |

## Block conditions

These are used in `target` and in the block slots of `mix.when`.

- Command-style string: `"minecraft:oak_stairs[half=top]"`, `"#minecraft:logs"`, `"*"`
- Range form: `{ "blocks": "minecraft:wheat", "state": { "age": { "min": 4, "max": 7 } } }`
- Combinations: `{ "any_of": [ … ] }`, `{ "all_of": [ … ] }`, `{ "not": … }`
- A group with `"registry": "biome"` becomes a biome group.

## `rules` fields

| Field | Value |
|---|---|
| `render` | `default`, `solid`, `cutout`, `translucent` |
| `cull_pass` | `true`, `false` |
| `sway` | 0 to 5 |
| `sound_category` | category name (`ns:name`) |
| `step_as` | `"ground"`. Treat the thin block in the foot cell as the ground, and also play the block below it as `bottom`. |

See [Render and sway](Render-and-Sway) and [Sounds and footsteps](Sounds-and-Footsteps) for what they do.

## `interact` fields

| Field | Value |
|---|---|
| `target` | block condition (same form as above) |
| `location` | Location condition at the right-clicked block. Same form as `location` in `mix.when`: `position` (x, y, z ranges), `biomes`, `dimension`, `light`, `can_see_sky`, `fluid`, `block`, `precipitation`. Leave it out for everywhere. |
| `predict` | `false` = do not predict, `true` = vanilla |

- Among the matching lines, the later line and the upper layer win.
  So you can block a wide area and bring back one spot with `true`.
- Each blocked right-click leaves one line in the client log.
  It has the block, the position, the dropped block changes, sounds and particles, and the winning line.

See [Right-click prediction](Right-Click-Prediction).

## `sound` fields

| Field | Effect |
|---|---|
| `defaults` | volume and pitch ranges for `layers` lines that do not set them |
| `categories` | Per category: `parent` (category to inherit missing names from), `footsteps: false` (silent footsteps), `actions` (action parents within that category) |
| `actions` | Override global action parents. Defaults: `run`, `wander` and `land` → `step`; `jump` → `wander`; `<action>_sneak` → silent. |
| `layers` | One sound name as several lines. Each line is `sound` (a name from the pack's `sounds.json`) or `include` (pull in another name). Lines can set `volume` and `pitch` (ranges), `delay_ms` (up to 1000) and `chance`. `chance` on an `include` line rolls once for the whole group. |
| `mix` | When the slots and situation in `when` match the step, multiply `volume`, `pitch` and `delay_ms` per channel. Or play `<name>.<action>` as well with `add`. |
| `entities` | Per entity: `locomotion` (`biped`, `quadruped`, or `none` = not handled by this mod) and `size_scaling` |

- "One of several" is chosen by the weights in the pack's `sounds.json` (several files under one name).
- `mix.when` conditions:
  - block per slot (`ground`, `top`, `bottom`, `through`, `enter`, `exit`)
  - `footwear`, `entity`
  - `location` (vanilla location predicate form: biome, dimension, light, fluid, `can_see_sky`, `precipitation`)
  - `weather`, `time`, `action`, `sneak`
  - An empty `when` always matches.
- `mix` channels: `ground`, `top`, `bottom`, `through`, `enter`, `exit`, `footwear`, `chime` (amethyst chime), `mob` (the vanilla footstep of a mob), `*` (every channel).
- Built-in default mix (packs override it):
  - With footwear, ground × 0.5, and through, enter and exit off.
  - Overlay block top × 0.15, and the block below × 0.05.
- ⚠ `structures` in `location` is rejected, because the client cannot know it.
