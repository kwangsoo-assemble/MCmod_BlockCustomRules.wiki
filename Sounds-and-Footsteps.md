# Sounds and footsteps

## Sound categories

Giving a block a `sound_category` changes the names of that block's sounds.

```
minecraft:block.stone.step  →  <category namespace>:block.<category>.step
```

- Steps, breaking, placing, hitting, falling and block-specific sounds (bells, doors opening and so on) all take the same path.
- `item.*` sounds are not touched.
- If the new name does not exist in any pack, it tries the action parent (for example `run` → `step`).
  Then it tries the category parent.
  At the end it plays the original vanilla sound.
- When a name is found, volume and pitch come from the pack definition.
- Sounds played by this mod are capped at volume 3.

## Footstep engine

The mod plays footsteps for players and mobs itself.
It covers entities within 16 blocks of the camera, at most 50, players first.

- One step every 0.95 blocks walked.
- Stairs and ladders have their own rules.
- The left foot and the right foot each look at their own block.
- Actions: `step`, `run`, `wander` (stopping, turning), `jump`, `land`, `land_light` (both feet), `climb`, `stairs_up`, `stairs_down`, `crawl`, `stand` (now and then while standing), and `<action>_sneak` while sneaking.
- Blocks without a rule look up vanilla names.
  Vanilla sounds that are not footsteps are skipped in favour of the parent action (`step`).
  Examples are `block.anvil.land` (a falling anvil) and `block.pointed_dripstone.land` (falling dripstone).
- Extra sounds:
  - `through`: walking through a non-colliding block in the foot cell, such as grass.
  - `enter` and `exit`: when the sound category of the foot cell changes.
  - Overlay blocks such as carpets and snow layers play both the top (`top`) and the block below (`bottom`).
- Thin supports such as bottom trapdoors and carpets are stepped on as themselves, even when placed over air.
- Footwear: the equip sound name of the feet item is used as a category.
  If a pack defines that category, boots get their own sound.
- Mobs: the same mob-specific sounds as vanilla, a four-legged (`quadruped`) rhythm, and size scaling (`size_scaling`).
- Step packets for other players from the server are blocked.
  So they do not double up with the sounds this mod plays.
- Silent (`Silent`) players and mobs make no footsteps.
  The landing sound of a silent player hitting a honey block hard is blocked too.
  It is the only landing sound vanilla plays without checking silence.

The sound fields of a rule file (`layers`, `mix`, `entities` and more) are on the [Rule files](Rule-Files) page.
