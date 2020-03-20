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
| timeLastPlayedReqiredDungeons | Maximum time in hours since the dungeons specified by other rules were finished. | Integer | 0 | 0 = ignore |
| requirements | The requirements to start this dungeon. | List of requirements | Empty list | How exactly a requirement is represented in YAML is determined by its type or even by a custom reader. See [here](#requirements). |
| keepInventoryOnEnter | If the inventory shall be kept when the player enters the dungeon. | Boolean | false |   |
| keepInventoryOnDeath | If the inventory shall be kept when the player dies. | Boolean | true |   |
| keepInventoryOnFinish | If the inventory shall be kept when the player finishs the dungeon. | Boolean | false |   |
| keepInventoryOnEscape | If the inventory shall be kept when the player escapes through a sign, command, losing the last life or anything else without finishing the dungeon. | Boolean | false |   |
| breakBlocks | If blocks may be broken. | Boolean | false |   |
| breakPlacedBlocks | If blocks that have been placed by players may be broken. | Boolean | false |   |
| breakWhitelist | Blocks that may be broken with or without specific tools. | Map of materials to break and tools to use to do so | null | Keep the value list empty to allow any tool. _breakBlocks_ must be true. |
| damageProtectedEntities | Entities that may not be damaged. | Set of entities | [ARMOR_STAND, ITEM_FRAME, PAINTING] | If this is left out and if breakBlocks is true, nothing will be protected by default. |
| interactionProtectedEntities | Entities that players may not interact with. | Set of entities | [ARMOR_STAND, ITEM_FRAME] | If this is left out and if breakBlocks is true, nothing will be protected by default. |
| placeBlocks | If blocks may be placed. | Boolean | false |   |
| placeWhitelist | Blocks that may be placed. | List of materials | null | placeBlocks is supposed to be set to "true" if this should be used. |
| initialLives | Initial per player lives. | Integer | -1 | Do not use this together with group lives. -1 = unlimited |
| initialGroupLives | Initial per group lives. | Integer | -1 | Do not use this together with player lives. -1 = unlimited |
| messages | Messages that can be sent in the dungeon. | Map of ID Integers and message Strings | Empty map | This can be set in edit mode with /dxl msg |
| secureObjects | Items that are given to other group members if the player who has them leaves. | List of materials | Empty list |   |
| gamePermissions | Permission nodes players have only in the dungeon. | List of permission nodes | empty list |   |
| title | The title that shows when the game begins. | Title data | TO DO | TO DO |
| rain | Enforces permanent downfall. | Boolean | null | null = Vanilla weather |
| thunder | Enforces permanent thunder. | Boolean | null | null = Vanilla weather |
| time | The world time in ticks. | Integer | null | null = Vanilla time |

* Boolean: "true" or "false"
* Integer: Numeric value; no decimals
* Double: Numeric value, decimals allowed
* String: Text
* List: A list of values
* Map: A list of key / value pairs

### Requirements
_TO DO_