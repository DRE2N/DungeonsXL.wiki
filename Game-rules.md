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
| timeToNextPlayAfterStart | The time in hours until a player can play this dungeon again after starting it. | Integer |   |  |
| timeToNextPlayAfterFinish | The time in hours until a player can play this dungeon again after finishing it. | Integer |   |  |
| timeToNextLoot | The time in hours until a player can get loot from this dungeon again. | Integer |   |   |
| timeToNextWave | The time until a new mob waves begins when enough mobs are killed. | Integer |   |   |
| timeToFinish | The time to finish the dungeon in seconds. If the group has no time left, the players get kicked. | Integer |   |   |
| gameMode | Vanilla game mode. | "ADVENTURE", "CREATIVE", "SPECTATOR" or "SURVIVAL" | SURVIVAL |   |
| fly | If players may fly. | Boolean | false |   |
| playerVersusPlayer | If players in general may hurt each other. | Boolean |   |   |
| friendlyFire | If players in the same group may hurt each other. | Boolean |   |   |
| gameCommandWhitelist | Commands that are not to be blocked. | List of commands | (empty) | The dxl.bypass permission still allows a player to perform commands. All /dxl commands are allowed by default. |
| mustFinishOne |   | List of dungeons |   |   |
| mustFinishAll |   | List of dungeons |   |   |
| timeLastPlayed |   | Integer |   |   |
| requirements |   | Map of requirements |   |   |
| keepInventoryOnEnter |   | Boolean |   |   |
| keepInventoryOnDeath |   | Boolean |   |   |
| keepInventoryOnFinish |   | Boolean |   |   |
| keepInventoryOnEscape |   | Boolean |   |   |
| breakBlocks |   | Boolean |   |   |
| breakPlacedBlocks |   | Boolean |   |   |
| breakWhitelist |   | Map of materials to break and tools to use to do so |   | Keep the value list empty to allow any tool. |
| damageProtectedEntities |   | List of entities |   |   |
| interactionProtectedEntities |   | List of entities |   |   |
| placeBlocks |   | Boolean |   |   |
| placeWhitelist |   | List of materials |   |   |
| initialLives |   | Integer |   |   |
| initialGroupLives |   | Integer |   |   |
| message |   | Map of ID Integers and message Strings |   |   |
| secureObjects |   | List of materials |   |   |
| gamePermissions |   | List of permission Strings |   |   |
| title |   | Title data |   |   |
| rain |   | Boolean |   |   |
| thunder |   | Boolean |   |   |
| time |   | Integer |   |   |

* Boolean: "true" or "false"
* Integer: Numeric value; no decimals
* Double: Numeric value, decimals allowed
* String: Text
* List: A list of values
* Map: A list of key / value pairs