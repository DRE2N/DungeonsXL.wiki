The _game rule priority system_ is an upcoming feature in DungeonsXL 0.12. In earlier versions, there is no well-ordered, central rule system and values are fetched directly from the main and floor configs.

***

1. [Inheritance system](#inheritance-system)
2. [Rules](#rules)

***


## Inheritance system

### 1. Game type
The game type you specify on the [ready sign](signs#ready).

### 2. [Dungeon config](dungeon-configuration) override values

### 3. [Floor config](floor-configuration) values

### 4. Dungeon config default values

### 5. [Main config](main-configuration) default values

### 6. Internal default values
If no values are set, DXL will use its internal default values.

## Rules
| Name | Explanation | Possible values | Default value | Annotation |
|---|---|---|---|---|
| isLobbyDisabled | If the Lobby is disabled. | Boolean | false | Works only with singleplayer dungeons without classes. |
| timeUntilKickOfflinePlayer | The time until a player who left the game gets kicked from the dungeon. | Integer | -1 (=never) |  |
| timeToNextPlay |   |   |   |   |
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
| build |   |   |   |   |
| initialLives |   |   |   |   |
| message |   |   |   |   |
| secureObjects |   |   |   |   |
| gamePermissions |   |   |   |   |

* Boolean: "true" or "false"
* Integer: Numeric value; no decimals
* Double: Numeric value, decimals allowed
* String: Text
* List: A list of values
* Map: A list of key / value pairs