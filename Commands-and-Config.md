All commands except `debug` need permission level 2.

| Command                                       |Does                                              |
| --------------------------------------------- |------------------------------------------------- |
| `/pathways give <players> <amount>`           |Grant Focal Shards                                |
| `/pathways take <players> <amount>`           |Remove Focal Shards                               |
| `/pathways set <players> <amount>`            |Set Focal Shards                                  |
| `/pathways reset <players>`                   |Wipe a player's ring, tasks and bounties          |
| `/pathways bounties <players>`                |Deal fresh bounties                               |
| `/pathways rebuild`                           |Rewrite the ProgressiveStages files from the tree |
| `/pathways debug [node]`                      |Show in chat what Pathways and ProgressiveStages see for you (and one node). Anyone may use it |

Each player's on-screen notices (progress popups, completion banner, sound) are saved in `config/foreverpathways-client.toml`. The whole tree is `src/main/resources/data/foreverpathways/tree.json`.

## Difficulty

Each world has a difficulty preset: **Easy**, **Normal** or **Hard**. It sets how many shards a player starts with, whether dying costs task progress, how long the death freeze lasts, and what every node costs.

| Difficulty | Starting shards | Progress lost on death | Freeze | Node costs |
| ---------- | --------------- | ---------------------- | ------ | ---------- |
| Easy       | 5               | None                   | 3 minutes  | 25% cheaper |
| Normal     | 3               | A quarter              | 5 minutes  | 5% cheaper  |
| Hard       | 2               | A quarter              | 10 minutes | Full cost   |

The first time a world starts, the preset is picked from the world's own difficulty and written into the config:

*   Peaceful and Easy pick **Easy**.
*   Normal picks **Normal**.
*   Hard and **Hardcore** pick **Hard**.

After that it is an ordinary setting. Change `preset` in `serverconfig/foreverpathways-server.toml` inside the world folder (on a dedicated server, inside the server's world folder) and restart. It is decided by the server and sent to every player who joins, so everyone on a server always plays the same difficulty.

Starting shards are handed out when a player first joins, so changing the preset later does not change them for players who already have theirs. Costs and death penalties follow the new preset straight away. The Grimoire's node pages show Hard costs.
