Almost every item is locked behind a node. This page says exactly what a lock does, and what it leaves alone.

## What a lock stops

*   A locked **item** cannot be used, placed, eaten, swung or worn. You can still carry it.
*   A locked **machine** (a furnace, a chest, a workstation, anything with a block entity) will not open, place or break.
*   Locked items cannot be crafted, which is the part ProgressiveStages does best.
*   **Bosses** cannot be hurt until the node that asks for them is reachable.

## What a lock leaves alone

*   Ordinary blocks (dirt, stone, wood, glass and so on) break and place freely, whatever you own.
*   **Doors, gates, buttons, levers and trapdoors** always work.
*   **Decoration and furniture** lock only the recipe. Anyone can place, use and break what a decoration node holds; the node only buys the recipe. A locked chair is still a chair someone else can sit on.
*   Whatever is in your hand still works against a locked block: you can build against a furnace you have not earned, or light a torch beside it.
*   Nodes are never taken away. Dying does not lock anything you own.

## Mods the tree does not know

If you run a mod this tree does not know, its items fall under the **Curiosities** node in the middle of the tree rather than staying locked forever.

## Why it works this way

ProgressiveStages' own switches are all or nothing: every locked item, everywhere. That makes a locked block poisonous to stand near, refuses a placement because of what you are looking at, and empties locked things out of your pockets. Pathways turns those switches off on first run and does the work itself, more narrowly. See [Installing](Installing) for the note about it.
