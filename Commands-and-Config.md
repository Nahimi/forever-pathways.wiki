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
