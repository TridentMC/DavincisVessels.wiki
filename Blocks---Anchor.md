(Tested with MC 1.7.10)

![Anchor](https://raw.githubusercontent.com/elytra/archimedes-ships-plus/1.9/wiki/Blocks/Anchor/anchor.png)

Used if you need to anchor to a point consistently. Do it in this order:

1. place one anchor on the ground an set it as ground-anchor (RIGHT CLICK)
2. place the second anchor on your ship and set it as ships-anchor (SHIFT RIGHT CLICK)
3. then activate the anchor-setup at the ships-anchor (RIGHT CLICK on it (no shift))

You can read in the chat, that the position was saved.

Both anchors will align on **top of each other** with ONE BLOCK of space.
If you align within range (about 20 blocks) of the anchor, the ship will snap to the position of the ground anchor!

HINTS TO AVOID GAME CRASHES:

If you move your ship, the Archimedes Ships Mod Plus creates a mobile entity, which is wrapped into an invisible four-side box. The edges of this box are the outermost (last) blocks on each side.
**Make sure that the ships-anchor-block is the deepest block on the bottom of your ship!!!**

If it is not the deepest, the ship will try to align with the ground-anchor with exactly one block of space. The ground-anchor penetrates the four-side box. That is impossible because you cant fly through a mountain :).
This crashes the game.


USAGE IN 1.10.2
1. Place one anchor on ground
2. Right click on that anchor, it will give a GUI with a slot on the left.
3. Place a second anchor in that slot, and click the Link button

The anchor in the GUI will now be linked to the first anchor. Place that second anchor on your ship.
When you align your ship while within range of the anchor on the ground, your ship will be moved. You may need to align your ship twice, first to position it above the anchor and second to align the ship in order to be disassembled.