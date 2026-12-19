# Builds

Since 2026-12-18, `main` is the Minecraft 26.4.1 build.
The 1.21.8 build moved to the [`1.21.8`](https://github.com/kwangsoo-assemble/MCmod_BlockCustomRules/tree/1.21.8) branch.
The other wiki pages describe the 1.21.8 build.
This page lists what differs on 26.4.1.

| | 26.4.1 (`main`) | 1.21.8 (`1.21.8` branch) |
|---|---|---|
| Mod version | `3.2.3+26.4.1` | `3.2.1` |
| Java | 25 | 21 |
| Requires | Fabric Loader 0.20.1+, Fabric API `0.169.5+26.4.1` | Fabric Loader 0.19.3+, Fabric API (command, lifecycle events, resource loader, rendering) |
| Works with | Sodium `0.9.4+mc26.4`, Iris `1.12.4+mc26.4`, Mod Menu `22` | Sodium 0.7.x (same result when Sodium renders terrain), Iris (shader pack waving and shadows are added on top of sway), Mod Menu (settings screen) |
| Release tags | `v<version>+26.4.1` ("Latest" on `main`) | `v<version>` (no suffix) |

## What differs on 26.4.1

### Render layers

In 26.4.1 the render layer belongs to the material of each quad (`BakedQuad.materialInfo()`), not to the block.
So when a block has a rule, its quads are handed over as copies.
The copies carry the layer of the rule and the sway shear.
The result matches 1.21.8.

- Terrain, pistons and falling blocks get a wrapped model (`render/RuleModel`).
  So the copies survive even when Fabric API swaps `tesselateBlock` for its own renderer.
- With Sodium, the layer read in `BlockRenderer.processQuad` is wrapped.
- 26.4.1 sends a moving block (piston or falling block) to the translucent pass as a whole if any of its quads is translucent.
  That check (`SubmitNodeCollection.submitMovingBlock`) follows the layer of the rule too.
- Held items, dropped items (`CuboidItemModelWrapper`) and block displays are covered too.
  Block displays go through `BlockModelRenderState.setupModel`, and `setupMesh`, which Fabric API calls instead.
- ⚠ 26.4.1 item and block-display sheets only have cutout and translucent.
  So `solid` is drawn as cutout there.
  Terrain keeps all three.
- When the `layer.*` of an Iris shader pack overlaps, the rule of this mod wins.
  It wraps the layer read of Sodium, which runs after Iris rewrites the quad header.
- Frame start is `LevelRenderer.render`.
- The Sodium cull pass is `AbstractBlockRenderContext.shouldDrawSide(Direction)`.

### Sounds and right-clicks

- In 26.4.1 the block place sound takes a `Holder<SoundEvent>`.
- The while-breaking sound comes from a lambda in `ClientLevel.playBreakingSound`.
  If that lambda is renamed, only the while-breaking sound rule silently drops out.
- In 26.4.1 sweet berry bushes are harvested on the server only, so the client predicts nothing there.
  `interact` `predict: false` matters for blocks the client changes first (trapdoors, doors, levers and so on).

### Figura

- With Figura (quadaFork 26.4.1, `0.1.6.32` or later), a player whose avatar calls `host:setStepSounds(false)` is treated like a silent player.
  This mod plays no footsteps for them.
- It is read by reflection, so nothing is needed without Figura.
- This came in `3.2.2`.

### Sodium internals

- ⚠ The Sodium side relies on Sodium 0.9.4 internals (`BlockRenderer.renderModel`, `processQuad`, `AbstractBlockRenderContext.shouldDrawSide`).
  Recheck when Sodium is updated.

## Building

26.4.1 (`main`): JDK 25, Loom 1.19.7 without mappings (26.x is not obfuscated), Gradle 9.8.
Put a Sodium jar in `.libs/` (`sodium-fabric-0.9.4+mc26.4.jar`, compile only).
The output is `build/libs/block_custom_rules-3.2.3+26.4.1.jar`.

1.21.8 (`1.21.8` branch):

```bash
# JDK 21
./gradlew build
# → build/libs/block_custom_rules-3.2.1.jar
```
