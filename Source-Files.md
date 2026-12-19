# Source files

| Folder | What |
|---|---|
| `rules/`, `config/` | reading rule files, conditions, layering, sources, mod options |
| `sound/` | sound categories, name lookup, `layers`, `mix`, server packet decisions |
| `step/` | footstep engine: step tracking, foot blocks, mobs, delay queue |
| `sway/`, `track/` | sway, entity tracking |
| `mixin/` | render, culling, sway, sound and right-click hooks |
| `screen/`, `command/`, `debug/` | settings screen, `/bcr`, sound debugger |
| `world/`, `game/` | clean-up on world change, game-side lookups |
| `interact/` | no right-click prediction: the flag that drops client world changes during block use |

The 26.4.1 build also has `render/RuleModel`, see [Builds](Builds).
