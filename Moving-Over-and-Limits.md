# Moving over and known limits

## Moving over

- Remove the old `block_render_rules`, `cull_pass`, `sway` and `presencefootsteps` jars from the mods folder.
  If they are present, the game tells you to remove them and does not start.
- The old `config/block_render_rules.json` is not read, and not deleted either.
  Move its rules into a pack or the new [mod options](Mod-Options) file.

## Known limits

- With shaders off, lighting on leaning blocks looks a little off.
  It looks natural with shaders on.
- Columns of the same block (sugar cane, bamboo) and hanging vines lean cell by cell.
- The effects are only visible and audible on clients that have the mod.
  Install it on other PCs for the same result there.
- The server does not send the jumps of other players, so those jumps make no footstep.
- ⚠ The Sodium side relies on Sodium internals (`BlockOcclusionCache.shouldDrawSide`, `BlockRenderer.renderModel`, `processQuad`).
  Recheck after upgrading Sodium.
  The 26.4.1 build relies on other internals, see [Builds](Builds).
