The **interact** sign generates a sign that players can touch. Other signs will then be triggered if their [interact trigger](signs#triggers) uses the given ID.

| Line | Input         | Example    |
|------|---------------|------------|
| 1st  | [Interact]    | [Interact] |
| 2nd  | {ID}          |            |
| 3rd  | ({Text})      | HELLO      |
| 4th  | ({More text}) | WORLD      |

Interact trigger IDs must be unique. If the second line is left empty, an unused ID will be chosen automatically.

Some signs, such as [leave](DungeonSign-Leave) and [ready signs](DungeonSign-Ready), generate interact sign triggers if their trigger line is left empty.