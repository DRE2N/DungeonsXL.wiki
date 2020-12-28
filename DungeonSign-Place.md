The **place** sign creates a space for a certain block to be placed.

| Line | Input                                | Example        |
|------|--------------------------------------|----------------|
| 1st  | [Place]                              | [Place]        |
| 2nd  | {Block ID}                           | LEVER,BUTTON   |
| 3rd  | ({Rotation},{fired sign triggers})   | SOUTH,DOWN,1,2 |
| 4th  | N/A                                  |                |

A rotation may be a [BlockFace](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/block/BlockFace.html).

The example triggers [sign triggers](signs#triggers) with the IDs 1 and 2.