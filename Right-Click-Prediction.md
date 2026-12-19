# Right-click prediction

When you right-click a block, the vanilla client changes it right away without waiting for the server.
Examples are opening doors, trapdoors and fence gates, levers, buttons, and picking sweet berries.
If the server cancels that click, the changed look shows for a moment and then snaps back.

Blocks with `predict: false` in an `interact` rule skip this prediction.
The block change, the sound and the particles are all skipped.
The click still goes to the server, and the block only changes the way the server says.

- A click the server allows changes the block once the answer arrives (one ping later).
- When the block passes the click on to the held item (placing a block and so on), it stays vanilla.
- Left-clicks and entity right-clicks stay vanilla.

The `interact` fields are on the [Rule files](Rule-Files) page.
On 26.4.1 sweet berry bushes behave differently, see [Builds](Builds).
