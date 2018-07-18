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
| timeUntilKickOfflinePlayer | The time until a player who left the game gets kicked from the dungeon. | Integer | 0 (= instant) | -1 = never |
| timeToNextPlayAfterStart |   |   |   |   |
| timeToNextPlayAfterFinish |   |   |   |   |
| timeToNextLoot |   |   |   |   |
| timeToNextWave |   |   |   |   |
| timeToFinish |   |   |   |   |
| gameMode |   |   |   |   |
| playerVersusPlayer |   |   |   |   |
| friendlyFire |   |   |   |   |
| gameCommandWhitelist |   |   |   |   |
| mustFinishOne |   |   |   |   |
| mustFinishAll |   |   |   |   |
| timeLastPlayed |   |   |   |   |
| requirements |   |   |   |   |
| keepInventoryOnEnter |   |   |   |   |
| keepInventoryOnDeath |   |   |   |   |
| keepInventoryOnFinish |   |   |   |   |
| keepInventoryOnEscape |   |   |   |   |
| breakBlocks |   |   |   |   |
| breakPlacedBlocks |   |   |   |   |
| breakWhitelist |   |   |   |   |
| damageProtectedEntities |   |   |   |   |
| interactionProtectedEntities |   |   |   |   |
| placeBlocks |   |   |   |   |
| placeWhitelist |   |   |   |   |
| initialLives |   |   |   |   |
| initialGroupLives |   |   |   |   |
| message |   |   |   |   |
| secureObjects |   |   |   |   |
| gamePermissions |   |   |   |   |
| title |   |   |   |   |
| rain |   |   |   |   |
| thunder |   |   |   |   |
| time |   |   |   |   |

* Boolean: "true" or "false"
* Integer: Numeric value; no decimals
* Double: Numeric value, decimals allowed
* String: Text
* List: A list of values
* Map: A list of key / value pairs