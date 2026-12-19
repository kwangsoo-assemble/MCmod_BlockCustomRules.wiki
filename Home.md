# MCmod_BlockCustomRules

A Fabric client mod that sets per-block render rules and sound rules from resource packs.
On top of texture draw mode, face culling and sway, it groups blocks into sound categories to change step, break and place sounds.
It also plays footsteps itself, so it replaces Presence Footsteps.
For chosen blocks it can stop the client from redrawing a right-click before the server answers.
Then there is no flicker when the server cancels the click.

It continues Block Render Rules 2.0.
The old repository name `MCmod_BlockRenderRules` moves to this repository.

The mod ships no rules of its own.
Rule files in resource packs and the mod options file decide the rules per block.
With no rules at all it behaves almost exactly like vanilla.
Footsteps sound like vanilla too.

## Pages

- [Render and sway](Render-and-Sway): texture draw mode, face culling and sway.
- [Sounds and footsteps](Sounds-and-Footsteps): sound categories and the footstep engine.
- [Right-click prediction](Right-Click-Prediction): blocks that wait for the server before they change.
- [Rule files](Rule-Files): where rule files live, their format, their order and every field.
- [Mod options](Mod-Options): `config/block_custom_rules.json` and the Mod Menu settings screen.
- [Commands](Commands): the `/bcr` command.
- [Server cue sounds](Server-Cue-Sounds): how a server keeps its own sounds from being changed.
- [Moving over and limits](Moving-Over-and-Limits): moving from the old mods, and known limits.
- [Source files](Source-Files): which folder does what.
- [Builds](Builds): the 26.4.1 build on `main`, the 1.21.8 build on the `1.21.8` branch, and how to build each.
- [History](History): the releases.

The other pages describe the 1.21.8 build unless they say otherwise.
[Builds](Builds) lists what differs on 26.4.1.

The short overview lives in the [README](https://github.com/kwangsoo-assemble/MCmod_BlockCustomRules#readme).

## Credits

The idea of leaning blocks by entity position came from [SWAY](https://github.com/RazorPlay01/SWAY) (RazorPlay01).
The footstep ideas (actions, extra sounds and mixing) came from [Presence Footsteps](https://github.com/Sollace/Presence-Footsteps) (Sollace, MIT).
No code was copied from either mod.
It was written from scratch.
