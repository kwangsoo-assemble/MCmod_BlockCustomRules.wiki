# Server cue sounds: the marker seed

A server can keep this mod from changing sounds it plays on purpose.

- If the top 16 bits of the sound seed are `0x5EED`, this mod neither replaces nor blocks that sound.
- The low 48 bits are still used to pick the file like vanilla.
  So the sound stays random as before.
- Server sounds from the `master`, `ui` and `music` sources are not changed either.
