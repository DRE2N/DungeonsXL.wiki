One of the most important things you need to understand in order to work effectively with DungeonsXL is the _game rule priority system_. _Game rules_ define the frame conditions of your DXL games.

***

1. [Inheritance system](#inheritance-system)
2. [Rules](#rules)

***


## Inheritance system
Game rules follow a principle of subsidiarity and can be fetched from multiple sources. Thus, dungeon and floor configurations are by design not created automatically. In case of contradicting game rules, only one rule will finally affect the game. Which one is determinated by the inheritance system (first = overriding; last = subsidiary):

### 1. Game type
The game type you specify on the [ready sign](signs#ready).

### 2. [Dungeon config](dungeon-configuration) override values

### 3. [Floor config](floor-configuration) values
Note that not all floor configuration values are game rules, like for example the list of invited players.

### 4. Dungeon config default values

### 5. [Main config](main-configuration) default values

### 6. Internal default values
If no values are set, DXL will use its internal default values.

## Rules
| Name | Explanation | Possible values | Default value | Annotation |
|---|---|---|---|---|
| isLobbyDisabled | If the Lobby is disabled. | Boolean | false | Works only with singleplayer dungeons without classes. |
| timeUntilKickOfflinePlayer | The time in seconds until a player who left the game gets kicked from the dungeon. | Integer | 0 (= instant) | -1 = never |
| timeToNextPlayAfterStart | The time in hours until a player can play this dungeon again after starting it. | Integer | 0 |  |
| timeToNextPlayAfterFinish | The time in hours until a player can play this dungeon again after finishing it. | Integer | 0 |  |
| timeToNextLoot | The time in hours until a player can get loot from this dungeon again. | Integer | 0 |   |
| timeToNextWave | The time until a new mob waves begins when enough mobs are killed. | Integer | 10 |   |
| timeToFinish | The time to finish the dungeon in seconds. If the group has no time left, the players get kicked. | Integer | -1 | -1 = no time limit |
| gameMode | Vanilla game mode. | "ADVENTURE", "CREATIVE", "SPECTATOR" or "SURVIVAL" | SURVIVAL |   |
| fly | If players may fly. | Boolean | false |   |
| playerVersusPlayer | If players in general may hurt each other. | Boolean | false |   |
| friendlyFire | If players in the same group may hurt each other. | Boolean | false |   |
| gameCommandWhitelist | Commands that are not to be blocked. | List of commands | (empty) | The dxl.bypass permission still allows a player to perform commands. All /dxl commands are allowed by default. |
| mustFinishOne | The dungeons of which one must be finished to start this dungeon. | List of dungeons | null | null = none |
| mustFinishAll | The dungeons of which all must be finished to start this dungeon. | List of dungeons | null | null = none |
| timeLastPlayed |   | Integer |   |   |
| requirements | The requirements to start this dungeon. | Map of requirements |   |   |
| keepInventoryOnEnter | If the inventory shall be kept when the player enters the dungeon. | Boolean |   |   |
| keepInventoryOnDeath | If the inventory shall be kept when the player dies. | Boolean |   |   |
| keepInventoryOnFinish | If the inventory shall be kept when the player finishs the dungeon. | Boolean |   |   |
| keepInventoryOnEscape | If the inventory shall be kept when the player escapes through a sign, command, losing the last life or anything else without finishing the dungeon. | Boolean |   |   |
| breakBlocks | If blocks may be broken. | Boolean |   |   |
| breakPlacedBlocks | If blocks that have been placed by players may be broken. | Boolean |   |   |
| breakWhitelist | Blocks that may be broken with or without specific tools. | Map of materials to break and tools to use to do so |   | Keep the value list empty to allow any tool. |
| damageProtectedEntities | Entities that may not be damaged. | List of entities |   |   |
| interactionProtectedEntities | Entities that players may not interact with. | List of entities |   |   |
| placeBlocks | If blocks may be placed. | Boolean |   |   |
| placeWhitelist | Blocks that may be placed. | List of materials |   |   |
| initialLives | Initial per player lives. | Integer |   |   |
| initialGroupLives | Initial per group lives. | Integer |   |   |
| message | Messages that can be sent in the dungeon. | Map of ID Integers and message Strings |   |   |
| secureObjects | Items that are given to other group members if the player who has them leaves. | List of materials |   |   |
| gamePermissions | Permission nodes players have only in the dungeon. | List of permission Strings |   |   |
| title | The title that shows when the game begins. | Title data |   |   |
| rain | Enforces permanent downfall. | Boolean |   |   |
| thunder | Enforces permanent thunder. | Boolean |   |   |
| time | Timer to finish the dungeon. | Integer |   |   |

* Boolean: "true" or "false"
* Integer: Numeric value; no decimals
* Double: Numeric value, decimals allowed
* String: Text
* List: A list of values
* Map: A list of key / value pairs