_Game types_ are usually defined by the ready sign. They contain a few game rules and override all config inputs. The implementation is mostly up to the dungeon builder and addons.

## Why do I need this?
Usually, you do not need game types unless you would like to use one map for multiple purposes. Game types are easier to use than configurations and dungeon builders without access to the server files are able to use them without help. Game types define [game goals](https://github.com/DRE2N/DungeonsXL/blob/master/core/src/main/java/de/erethon/dungeonsxl/game/GameGoal.java) which is important for special games like Bedwars. If nothing is specified, the game ends when the end sign is reached.

## List
| Type | Sign ID | Goal | Description |
|------|---------|------|-------------|
| Custom | Custom | END | All values are fetched only from configurations. |
| Default | Default | END | Technically a quest game type. |
| Adventure | Adventure | END | No PvP. The default build rules of Vanilla Minecraft's adventure mode are used. |
| Adventure - Time is Running | Adventure TiR | TIME_SCORE | Adventure but with a timer. Players are supposed to kill as many monsters and players as possible. |
| Apocalypse | Apocalypse | HIGHSCORE | PvP, PvE and no building. The players are doomed. |
| Apocalypse - Last Man Standing | Apocalypse LMS | LAST_MAN_STANDING | The group that survives the longest wins. |
| Apocalypse - Limited Mobs | Apc Limited | END | A less competetive apocalypse game that is supposed to end if all mobs are slain. |
| Apocalypse - Time is Running | Apocalypse TiR | TIME_SURVIVAL | The game ends after a specific time and players are supposed to survive until then. |
| Bedwars | Bedwars | LAST_MAN_STANDING | Group players cannot respawn after their bed is destroyed. The last group wins. |
| Player versus Environment - Last Man Standing | PvE LMS | LAST_MAN_STANDING | PvE until only one group is left. No PvP. |
| Player versus Environment - Limited Mobs | PvE Limited | END | PvE until all monsters are slain. |
| Player versus Environment - Time is Running | PvE TiR | TIME_IS_RUNNING | PvE until the time is over. |
| Player versus Player - Factions Battlefield | FactionsPvP | LAST_MAN_STANDING | A war system for Factions plugins that is yet to be implemented. |
| Player versus Player - Last Man Standing | PvP LMS | LAST_MAN_STANDING | PvP until only one player is left. |
| Quest | Quest | END | Solve a quest. No PvP and building. |
| Quest - Time is Running | Quest TiR | END | A quest, but with a timer. |
| Test | Test | END | The game type used by /dxl test. Almost everything is allowed except PvP. |
