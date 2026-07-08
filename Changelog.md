This changelog covers changes as of DungeonsXL Beta 0.8.2. [Earlier versions](https://github.com/DieReicheErethons/DungeonsXL) were maintained by the developers of _Die Reiche Erethons_.

# Upcoming
## Unconfirmed
* New features:
  * [More pets](../issues/108)

## Release
* 1.0
  * Better, more dynamic way to enter dungeons

## Beta
### Future feature updates
* New features:
  * Integrations:
    * [FactionsXL](../issues/129)
  * [Global placeholder system](../issues/537)
  * ["Spectator" implementation of DInstancePlayer](../issues/429) 
  * [command reward](../issues/694)

### [Bugfix patches](../milestone/11)
* Bugfixes:
  - [ ] [Fixed plugin breaking randomly (/dxl leave)](../issues/225), [also](../issues/312), [also](../issues/542)
  - [ ] [Fixed finishing dungeons](../issues/216)

### [0.19](../milestone/14)
* New features:
  * New build system
  - [ ] [New mob set system](../issues/383)
  - [x] [Overhauled trigger system](../issues/452)
  - [x] Fixed and streamlined the build process, no more reliance on broken infrastructure
  - [x] Added support for modern post-hard fork Paper
* Changes:
  - [x] Plugin now compiles against Spigot 26.2
  - [x] Fixed many compatibility regresses for all Minecraft and Java versions, so it's now technically compatible with 1.8.8-26.2 and Java 8 and higher (again)
  - [x] Consolidated a lot of old libraries (including ItemsXL) into "XLib"
  - [x] We're now using the MiniMessage version bundled with Paper, so the <red>message</red> format isn't available on Spigot anymore but only on Paper and its forks (such as Purpur). You can still use classic &4color codes on Spigot.
* Removed features:
  - [x] multi floor dungeons
  - [x] Legacy mob wave system and progress triggers

# History
## Beta
### 0.18.x / [0.19.x](../milestone/11)
* Bugfixes:
  - [ ] [Fixed plugin breaking randomly (/dxl leave)](../issues/225), [also](../issues/312), [also](../issues/542)
  - [ ] [Fixed finishing dungeons](../issues/216)

### [0.19](../milestone/14)
* New features:
  - [ ] [New mob wave system](../issues/383)
  - [ ] [Overhauled trigger system](../issues/452)

### [0.18](../milestone/13)
* New features:
  * World loading performance improvements
  * Improved directions util (support for e.g. NNE for north-northeast)
  * Support for BossShopPro
  * API module
    * Event system
    * Game rule API
    * New sign system and API
    * [Group adapter API](../issues/91)
  * Parties integration
  * Built-in command signs
  * Official support for French and German language
  * Place signs now take a numeric parameter that fires a sign trigger with it as the ID when the block is placed
  * [All containers can now be dungeon chests](../issues/666) and all doors including trap doors can be locked doors
  * [Send an error message when a dungeon without a ready sign is played](../issues/707)
  * [Send information which requirements aren't fulfilled](../issues/750)
  * Additional requirements check when the dungeon loads
  * New game rules:
    * [gameGoal](../issues/518)
    * [difficulty](../issues/621)
    * [fireTick](../issues/348)
    * [blockFadeDisabled: Feature to block e.g. melting of ice](../issues/348)
    * [deathScreen: Heals the player and copies him to the respawn location instead of actually killing him](../issues/734)
    * [foodLevel](../issues/699)
    * [escapeLocation and finishLocation: Sets the location where the player is teleported when he finishs or escapes from the dungeon](../issues/598)
    * [interactionBlacklist: A list of items you can't use to interact with blocks, e.g. buckets to take fluids](../issues/536)
    * resetClassInventoryOnRespawn
    * useNativeCitizensRegistry (unsupported): Allows to spawn Citizens into the plugin's own registry. This may be more compatible with addons but bumps ID numbers endlessly
    * mobItemDrops and mobExpDrops: Allows to enable / disable or whitelist mobs to drop items / exp
  * [Global dungeon access time frame requirement](../issues/328)
  * /dxl announce command
  * DXL now saves & restores all attributes
  * [/dxl delete now looks for MFDs that contain the map and removes it from them or deletes them if the map is a start or end floor](../issues/768)
  * [Reworked group signs:](../issues/732)
    * Touching while in a group now adds the whole group to the sign if the sign was empty
    * If the sign was not empty and if the player is not the leader of his group, the player leaves his group and joins the group on the sign
* Changes:
  * DungeonsXL now depends on the Spigot API, not Bukkit
  * Updated to Commons 6.2.1
  * Updated to Caliburn 1.0 Release Candidate 2
  * New language file system
  * Switched GUI library to Vignette
  * New legacy support system
  * Code improvements and modernizations for 1.13-1.16
  * [breakWhitelist and breakPlacedBlocks now complement each other](../issues/616) (that means if a block is on the breakWhitelist, it will be breakable even if it is not placed; if it is placed, it will be breakable even if it is not on the whitelist)
  * Renamed "timeLastPlayed" to "timeLastPlayedRequiredDungeons"
  * Game rules are now "dungeon rules" which means they are known before the game is initialized
  * Message and similar signs are now initialized when the world loads instead of when the game starts
  * Signs similar to the message sign now take their text from the same game rule as message signs
  * Renamed "message" game rule to "messages" for consistency
  * Changed hologram sign line separator from `/` to `<br>`
  * Instances now aren't deleted with a repeating task but whenever the last player leaves them
  * Instance IDs now use a static counter
  * Redstone signs now use themselves as the block to power if they are not wall signs
  * Announcers with interval <= 0 are now disabled
  * Switched to Bukkit's permission system
  * Several features now depend on their game rule, including timeToFinish which now requires the gameGoal to be either TIME_SCORE or TIME_SURVIVAL
  * [mustFinish*, timeToNextPlay* have been replaced with requirements](../issues/881)
* Removed features:
  * Everything related to chunk loading
  * Game types and game type parameter on ready signs
  * Old CommandsXL command signs
  * Legacy custom mob system
* Bugfixes:
  * [Fixed edit permissions getting added to the wrong world](../issues/901)
  * Made teleport signs more accurate
  * [Fixed that players sometimes don't die](../issues/884), [also](../issues/871)
  * [Fixed placeable block position check](../issues/870)
  * Edit players now always respawn in their edit world if they die
  * Invalid requirements are now ignored and don't cause exceptions
  * [Fixed Citizens NPCs being treated as players in some cases](../issues/874)
  * [Fixed import command NPE](../issues/863)
  * Fixed bed sign initialization
  * Fixed lives sign NPE
  * [Fixed entity combustion](../issues/832)
  * [Improved exception handling for dungeon signs](../issues/799)
  * Fixed worlds being loaded twice at the same time (1.14)
  * Fixed resetting experience statistics instead of actual EXP after entering dungeon
  * [Fixed EXP loss after dying in a dungeon with keepInventoryOnDeath: true](../issues/579)
  * [Fixed that end signs didn't work when the player quit the server while being in a dungeon before](../issues/594)
  * [Fixed that use item triggers didn't work when a block was touched directly](../issues/593)
  * [Fixed bug where old game instances were kept in memory and only deleted on startup](../issues/506)
  * [Fixed keepInventoryOnDeath duplicating items in 1.14+](../issues/647)
  * Improved script sign compatibility
  * [Fixed possible memory leak](../issues/746)
  * [Block signs now work even if they are not placed on ground](../issues/604)
  * [Fixed that global signs couldn't load startIfElementsAtLeast from file](../issues/638), [also](../issues/683), [also](../issues/700)
  * [Once more: Portal rotation](../issues/668)
  * [Requirements now work in the main config](../issues/679)
  * [Fixed that "choose class" message was sent even if classes weren't needed](../issues/670)
  * [Fixed ProjectileSource -> Entity ClassCastException](../issues/735)
  * Fixed redstone trigger behavior
  * [Fixed script sign NPE](../issues/632)
  * [One bugged sign now does not stop the game initialization process anymore](../issues/542)
  * Fixed world loading / unloading / saving issues
  * [Fixed DPlayerJoinDGroupEvent.getDPlayer() being null bug](../issues/661)
  * [Fixed teleport sign rotation check in 1.13+](../issues/633)
  * [Fixed some (potential) problems with Citizens](../issues/772)
  * [Added lobbyContainersEnabled config value that forbids users to use containers before the game has started](../issues/808)
  * [Fixed MFD bug when floor does not exist](../issues/769)
  * [Fixed teleport signs not being accurate](../issues/852)
  * Fixed NPE while disabling the plugin
  * Fixed removeWhenPlayed and floorCount MFD settings
  * [Fixed portal checks ignoring world](../issues/663), [also](../issues/919)
  * [Groups can't be disbanded while in dungeon anymore](../issues/879)
* Meta:
  * Added Travis CI integration
  * Improved compilation speed

### 0.17.8
* [Fixed script sign behavior](../issues/443), [also](../issues/563)
* Improved group disbanding message

### 0.17.7
* Fixed door signs in 1.13+

### 0.17.6
* New features:
  * [Added a "note" sign that can be used to add notes in edit mode that are invisible in games](../issues/511)
  * Added PlaceholderAPI integration
* Bugfixes:
  * [Fixed command sign NPE](../issues/544)
  * [Fixed NPE when players die in a dungeon](../issues/546)

### 0.17.5
* New features:
  * [Added dungeon chests that allow items from loot tables to be put into a chest](../issues/509)
  * [Added enderchest, bed and dispenser permissions in addition to bypass node](../issues/417)
  * [Added %block_x%, %block_y% and %block_z% placeholders to the externalMobProviders map in the main config. They are replaced with whole numbers instead of decimals as some mob plugins don't support them](../issues/538)
  * Added "fly" game rule
  * Added a legacy sign type check to prevent sign types that have been replaced but still exist for compatibility from being used for new signs
* Changes:
  * "Chest" signs have been renamed to "RewardChest" signs. Older signs are still supported
  * Reward and dungeon chest signs now work without a chest attached. They set a chest automatically where they stand and fill it with the contents of their loot table.
  * [Groups are not necessarily tied to colors anymore - this allows more than 15 groups per game](../issues/516)
  * Recoded announcement cache initialization
  * Code improvements and cleanups
* Bugfixes:
  * /dxl reload and /dxl now show the amounf of maps correctly
  * [Fixed loading global data in worlds that are not loaded on startup (like Multiverse worlds)](../issues/447), [also](../issues/513)
  * [Fixed group and game sign rotations](../issues/501)
  * [Fixed gamemode not being reset if keepInventory is true](../issues/491)
  * [Improved configuration error handling](../issues/523)
  * [A player's flight (all versions), invulnerability and collidability (only 1.9+) states are now saved and, if necessary, restored after entering a dungeon](../issues/535)
  * [Fixed NPE on weather change in a game world if the game has not started yet](../issues/538)
  * Fixed NPE on entity interaction in a game world if the game has not started yet
  * Fixed message select class message when a player clicks a ready sign
  * Properly close I/O streams
  * Fixed announcers in 1.13.x

### 0.17.4
* Updated the item library, Caliburn, to its latest version (0.5.4). This resolves multiple problems in 1.13.2 - including the ready sign issues.

### 0.17.3
* Fixed keepInventory killing players after they leave the dungeon even if not necessary

### 0.17.2
* Updated to Minecraft 1.13.2
* Removed NoReload
* Fixed mob trigger ID issues

### 0.17.1
* Bugfixes:
  * [Fixed global signs being set to 0 maximum elements on /dxl reload or restart](../issues/471)
  * [Fixed issue with 1.8.8 compatibility](../issues/472)
  * [Fixed inventory GUIs, including the reward screen, not opening](../issues/473)

### [0.17](../milestone/12)
* Changes:
  * Update to DRECommons 5.1
  * Code improvements:
    * [New code to load global protections](../issues/122)
    * Better toString() methods for debug
    * Proper dependency injection
* New features:
  * Items:
    * [Dungeon only items that cannot be taken out of a dungeon](../issues/351)
    * [Key items requirement](../issues/364)
    * [Forbidden items requirement](../issues/437)
  * [Dynmap integration](../issues/420)
  * [Possibility to load dungeons without portals if a group or game sign is full](../issues/451)
  * 1.13.1 compatibility
* Removed features:
  * /dxl deletePortal command
* Bugfixes:
  * [Auto ready behavior](../issues/435)
  * [Fixed resetting health in 1.8.8](../issues/468)

### 0.16.3
* New features:
  * Reimplemented timeToNextLoot game rule
* Bugfixes:
  * Fixed /dxl lives NPE if the sender is not in a dungeon

### 0.16.2
* New features:
  * [Readded chat in edit mode](../issues/457)
* Bugfixes:
  * [Fixed entity protection game rules](../issues/456)
  * [Fixed /dxl rename](../issues/454)
  * Fixed MFDs not linking correctly

### 0.16.1
* Changes:
  * Merged external mob signs and mob signs. This reduces duplicated code and hopefully resolves problems with multiplied amounts of mobs spawned. See [here](../issues/442) and [here](../issues/321)
  * Merged floor and end signs to reduce duplicated code
* New features:
  * [Reworked tutorials](../issues/319), [also](../issues/352). They now support MFDs, are less error prone and don't depend on deprecated methods anymore
* Bugfixes:
  * Fixed max instances setting
* Removed features:
  * Removed MythicMobs signs (have been deprecated in favor of ExternalMob signs a long time ago)
  * Removed unsafe performance tweaks

### [0.16](../milestone/10)
* Code changes:
  * Updated to Caliburn 0.4.5 and DRECommons 4.3
  * Use DRECommons PlayerCollection
  * No more direct NMS usage
  * Java 8
  * [Got rid of as many deprecated methods as possible to make DXL ready for 1.13](../issues/333)
  * Improved stability of instantiation system
  * ... and more
* New features:
  * [Floor config setting to modify world environments](../issues/362)
  * [Readded sound signs](../issues/366)
  * [Sign localizations](../issues/228)
  * [Finished break / build rules](../issues/234)
  * [Per floor weather and time settings](../issues/237)
  * [Retry countdown for started dungeons instead of just for finished ones](../issues/241), [also](../issues/367)
  * [Added a list for protected entities](../issues/301)
  * [Reworked global signs](../issues/372), [also](../issues/77)
  * Erroneous signs now print debug output at least in some cases
  * LWC integration
  * 1.13 compatibility
* Misc:
  * ["0" is now the default value for timeUntilKickOfflinePlayer](../issues/327)
* Bugfixes:
  * [Fixed compatibility with CraftBukkit](../issues/308)
  * [Fixed Citizens support](../issues/166), [also](../issues/235)
  * [Fixed reward bugs](../issues/226), [also](../issues/257), [also](../issues/261)
  * [Fixed sign protections](../issues/215), [also](../issues/246)
  * [Fixed offline players not leaving the dungeon properly when the server stops](../issues/240), [also](../issues/244), 
  * [Fixed death message visibility](../issues/234)
  * [Teleportations now consider pitch and yaw](../issues/234)
  * [Better error handling if HolographicDisplays is not enabled but hologram signs are used](../issues/267)
  * [Fixed saving health scales](../issues/239), [also](../issues/271), [also](../issues/373)
  * [Messages are not sent to players who are offline anymore](../issues/311)
  * Fixed announcers
  * [Fixed level requirement with keepInventoryOnEnter](../issues/367)
  * [Requirements aren't demanded anymore if players have the ignorerequirements permission node](../issues/367)
  * Fixed NPE on portal cration
  * [Fixed portal rotation (like, for real this time)](../issues/9)
  * Fixed water portal protection
  * [Fixed game sign protections](../issues/246)
  * [Fixed /dxl group show NPE](../issues/286)
  * [Reviewed global protection persistence](../issues/294), [also](../issues/302)
  * [Fixed /dxl reload bug](../issues/368)
  * [Fixed instance deletion problems, improved stability](../issues/396), [also](../issues/335)
  * [Eliminated circumstances where the game can be null](../issues/414)
  * [Improved dungeon sign error handling](../issues/411)
  * [Improved error handling if a world saved in a serialized location is unloaded](../issues/410)
  * [Fixed wrong allocation of players to instances after restart](../issues/407)
  * [Fixed NPE if the dungeon of a group / game sign is unknown](../issues/419)
  * [Fixed incompatibility with plugins that change sign blocks onSignChange](../issues/423)
  * [Fixed that players were teleported to the spawn instead of their last location after exhausting all lives](../issues/341)
  * [Fixed load order with Citizens & its addons](../issues/430)
  * [Fixed live counter](../issues/384), [also](../issues/440)
  * Fixed script signs overriding block sign blocks with their own replacement air
  * [Fixed dungeon portals teleporting players into the nether](../issues/444)

### 0.15.7
* Code changes:
  * Refactored listeners
  * [Recoded chat system](../issues/207)
  * ...and more
* New features:
  * Made a few buttons translatable
  * Groups now have the name of their color instead of an ID name
  * Group tags flying over the head if enabled
* Bugfixes:
  * Fixed BossShop integration
  * [Fixed that tems in hand are lost when a player creates a portal](../issues/209)
  * [Fixed CustomMobs incompatibility](../issues/204)
  * [Fixed death messages and keepInventoryOnDeath issue](../issues/210)


### 0.15.6
* New features:
  * Added 1.11-1.11.2 support module for ResourcepackAPI

### 0.15.5
* New features:
  * /dxl test now works in edit worlds
* Code changes:
  * Recoded /dxl play command
  * Recoded floor / finish system (should be more reliable now)
  * Compiled against BRCommons 1.0.6
* Bugfixes:
  * The console may now execute /dxl kick; dxl.kick node now works as it should
  * Fixed some bugs with multi floor dungeons
  * [Fixed dungeon config initialization bug](../issues/192)
  * Fixed /dxl test command
  * Game types without rewards now don't give rewards anymore
  * ...and a few minor things

### 0.15.4
* New features:
  * ActionBar sign
  * Title sign

### 0.15.3
* Code changes:
  * Compiled against BRCommons 1.0.5
  * ...and some improvements which are linked to the bugfixes
* Bugfixes:
  * Fixed a minor shading bug
  * [Fixed /dxl reload breaking games](../issues/185)
  * [Made DXL player representation getters more robust](../issues/181)
  * [Fixed end sign NPE](../issues/177)
  * Announcers are not sent to players in an instance anymore
  * Fixed rename command not updating sign data

### 0.15.2
* New features:
  * [Rename command that allows you to rename floors without breaking dungeons, signs etc.](../issues/41)
  * [Delete command](../issues/41)
* Bugfixes:
  * [Fixed incompatibility with some plugins that forcefully set a gamemode after teleporting into a world](../issues/184)
  * Fixed /dxl lives NPE
  * [Fixed /dxl invite NPE](../issues/186)
  * Blocked PlugMan (just for DungeonsXL)

### 0.15.1
* Code changes:
  * Compiled against BRCommons 1.0.3 and Caliburn 0.2.3
  * Removed performance debug
* New features:
  * Custom ready titles
* Bugfixes:
  * [Fixed cloned Citizens](../issues/166)
  * Fixed that Citizens were regarded as players in some cases
  * [Fixed bug with overscaled health](../issues/175)
  * [Fixed bug when a player tries to loot a chest for the second time](../issues/177)
  * [Fixed erroneous MFD check](../issues/183)
  * [groupColorPriority list is now fixed automatically if it's wrong / in the old format](../issues/174)

### [0.15](../milestones/Beta%200.15)
* Code changes:
  * [Recoded player persistence system](../issues/117)
  * [Clean up API](../issues/102)
  * Recoded tutorial system
  * Compiled against BRCommons 1.0.2 and Caliburn 0.2.2 for Minecraft 1.11
  * ...and more.
* New features:
  * Improve treasure inventory
  * [More configurable block protection system](../issues/116)
  * [New game block system](../issues/125)
    * Team bed
    * Team flag
    * Protection
    * Locked door
  * [Group colors](../issues/127)
  * [Group lives](../issues/128)
  * [Allow other materials for portals](../issues/9)
  * [BossShop integration](../issues/126)
  * Allow player instead of group for /dxl group show and /dxl enter
  * Game goal system to handle win / finish conditions
  * Improved game type system
  * [Per dungeon resource packs](../issues/154)
* Bugfixes:
  * [Fixed /dxl reload](../issues/121)
  * Fixed /dxl lives receiver bug
  * [Fixed portal facing bug](../issues/9)
  * [Fixed portal chat spam](../issues/9)
  * [Fixed portal teleportation bug](../issues/119)
  * Fixed open door sign
  * Fixed /dxl list NPE
  * Use double jump bugfix only when placeBlocks is false
  * [Fixed compatibility issue with health scale lower than 20](../issues/137)
  * Fixed games not marked as started (resolves friendly fire and pvp rule bugs and maybe more unknown problems)
  * [Fixed /dxl msg command if no floor config exists](../issues/144)
  * [Fixed ghost sign bug](../issues/147)
  * [Fixed play command in edit mode](../issues/151)
  * [Fixed edit invitations](../issues/141)
  * [Fixed PvE exception in 1.8.x and lower](../issues/162)

### 0.14.4
* New features:
  * [Enhanced loot chests / loot tables](../issues/104)
* Bugfixes:
  * /dxl reload now works with all reloadable features

### 0.14.3
* Code changes:
  * Compiled against Caliburn 0.2
* New features:
  * Disabled block burning in instances (except because of flint and steel)
* Bugfixes:
  * Create .raw only when needed

### 0.14.2
* Code changes / bugfixes:
  * [Recoded reward chest / item reward system](../issues/113)
* New features:
  * Erroneous chest signs are now marked in game and cause a log message

### 0.14.1
* Bugfixes:
  * Made some classes public to allow JavaDoc generation
  * Fixed NullPointerException with sign data
  * [Fixed ready signs without floor config](../issues/111)

### 0.14
* Code changes:
  * Created fake registry to resolve Citizens save file spam and ID bumping
  * [Recoded world system](../issues/94)
  * Compiled against BRCommons 1.0.1 for Minecraft 1.10.2
  * Minor changes to the command system
  * [Experimental performance tweaks](../issues/39)
    * Files are now copied asynchronously in many cases
    * Instances are now loaded asynchronously
    * Tweaks can be enabled / disabled in the main config
  * Switched to multi module project setup
  * Compiled against Caliburn and IXL 0.1.8
* New features:
  * [Commands](../issues/41):
    * Kick command
    * Import command
    * Status command
  * [Fortune trigger](../issues/105)
  * [Backup system](../issues/103)
* Bugfixes:
  * Fixed ClassCastException with WaveTrigger
  * Teleport signs now work correctly with scripts
  * Fixed message sign and secure objects
  * Fixed ItemsXL integration
  * ...and more

### [0.13](../milestones/Beta%200.1)
* Code changes
  * Improved trigger code
* New features
  * Signs:
    * [Start sign enhancements](../issues/16)
    * [Drop](../issues/14)
    * Lives modifier
    * Timer for ready signs
    * Open door
    * [Hologram sign](../issues/4)
  * Permission requirement
  * Signs now also accept right clicks instead of sending a message that the player has to left-click the sign
* Bugfixes:
  * Compiled against Caliburn 0.1.6 (resolves classes bug)
  * Fixed game sign exception
  * Fixed a few exceptions

### [0.12](../milestones/Beta%200.12)
* Code changes:
  * Compiled against BRCommons 1.0 for Minecraft 1.10
  * [Complete player handling rewrite](../issues/63)
* New features:
  * [Permission bridge](../issues/42)
  * [Config value priority system](../issues/61)
  * [Globally announce games](../issues/40)
  * [Script system](../issues/48)
    * Announcements
    * Classes
    * Mobs
    * Signs
  * Group size requirement
  * Disabled weather in edit worlds
  * [Support for ItemsXL](../issues/15) / [CaliburnAPI](../issues/74)
  * [Added maxInstances config value to prevent overloading](../issues/86)
  * [Added teleport sign](../issues/85)
* Bugfixes:
  * DPlayerUpdateEvent is now fired correctly
  * [Fixed all dungeons being ended when an end sign is triggered](../pull/82)
  * [Fixed NullPointerException with redstone signs](../pull/82)
  * [Fixed ConcurrentModificationException with trigger signs](../pull/82)
  * Fixed language file serialization
  * [Fixed arrows treated as MythicMobs](../issues/88)
  * [Fixed finishing dungeon when a player leaves the group](../issues/80)
  * [Better wave mob count calculation](../issues/89)
  * [Overhauled messages](../issues/90)
  * ...and more
* Removed or deprecated features:
  * Extended support only for Minecraft 1.7.x and 1.8.x

### 0.11.4
* Bugfixes:
  * [Fixed a serialization bug with higher custom health values](../issues/78).

### 0.11.3
* Bugfixes:
  * Fixed dungeon entering issues.

### 0.11.2
* Bugfixes:
  * Forbid some abusable group commands while in dungeon
  * Fixed death console error

### 0.11.1
* Code changes:
  * Compiled against BRCommons 0.5.2 for Minecraft 1.9.4
* Bugfixes:
  * Fixed /dxl lives command message

### [0.11](../milestones/Beta%200.11)
* Code changes:
  * Events: Created and implemented a whole bunch of events
  * Trigger API
  * Reward API
  * Custom sign API improvements
  * Requirement API
  * Game type API
  * Global protected blocks API
  * Restructure packages
  * Rewrite task handling
  * Use Maven
  * Use BR-Commons
  * [Rewrite portals: Use PlayerMoveEvent instead to support different portal types in the future](../issues/9)
  * Rewrote permission system
  * Miscellaneous improvements
* New features:
  * Metrics integration
  * Command white / blacklist in dungeon
  * Advanced groups:
    * Different groups in one dungeon
    * Advanced group support for signs
    * Group command
    * Group names
    * Group captains
    * Enter command
  * Advanced game types:
    * Adventure
    * Adventure - Time is Running
    * Apocalypse - Last Man Standing
    * Apocalypse - Limited Mobs
    * Apocalypse - Time is Running
    * Player versus Environment - Last Man Standing
    * Player versus Environment- Limited Mobs
    * Player versus Environment- Time is Running
    * Player versus Player - Last Man Standing
    * Player versus Player - Factions Battlefield
    * Quest
    * Quest - Time is Running
    * Test
    * Tutorial
    * Default
  * Block modification and gamemode rules
  * PvP rules
  * Reworked test command
  * Secure mode
  * Time is running mode
  * Title messages can now be disabled through the main config
  * Level requirements and rewards
  * Wave trigger and sign
  * External mob sign
  * Integrations:
    * Citizens
    * Integration with any custom mob plugin that provides a spawn command with world and coordinates (built-in: MythicMobs, InsaneMobs & CustomMobs)
  * Progress trigger
* Bugfixes:
  * Fixed chest signs
  * Fixed /dxl play|test bug when the map isn't saved yet
  * Fixed /dxl list bug if no floor config exists
  * Fixed DXL data save bug
  * Fixed exception if no DXL data file exists
  * Fixed /dxl edit not working without permission even if the player is invited
  * Fixed keepInventoryOnDeath
  * Fixed /dxl test requirement check
  * Fixed that only wall signs worked as DXL signs
  * Fixed lives in tutorial and test mode
  * [Fixed inventory bugs](../issues/19)
  * [Fixed error handling when dungeons are set up incorrectly](/issues/35)
  * Fixed [loot inventory bug](../issues/19)
  * Fixed M trigger for MythicMobs
  * Fixed natural mob spawning in edit / game worlds
* Removed or deprecated features:
  * Deprecated the MythicMobs sign
  * Deprecated the /dxl deleteportal command

### [0.10](../milestones/Beta%200.10)
* Major part of a major code cleanup
  * Variable, class and package names
  * Package structure
  * Replace static fields with variables of an instance of the main class
  * Replace field references with getters and setters
  * Replace if { if { if { blocks with returns
* Command signs with CommandsXL
* Rewrite sign system with an API to add custom signs
* Use SuperPerms instead of Vault when possible
* Rewrite lives system
* Link maps together to create dungeons with multiple floors
* Added permission node "dxl.bypass" to use beds, enderchests, commands etc. in dungeons
* Rewrote the message system
* Config files (config.yml and languages/en.yml) now generate automatically on server start
* Floor signs to join the next floor
* Beautified a lot:
  * Command system rewrite (similar to ItemsXL)
  * Send screen messages containing dungeon and floor
* Fix DSavePlayer inventory bug (fixed it provisionally, enough for a Beta build :p )
* Added /dxl break command sothat it's finally possible to get rid of DXL signs and portals outside dungeons
* Deprecated /dxl deleteportal command. It'll get removed sooner or later
* ...and more :)

### 0.9.6
* Money as a reward: Add one line to your [chest] sign that contains a number.
* Money fees: All you need to do: Put "fee: <amount>" to your dungeon config.
* Optimization for 1.8.8: Nothing noticable.
* Command to play dungeons without portal: _/dxl play_.
* Split keepInventory to keepInventoryOnEnter, OnEscape, OnFinish and OnDeath: keepInventoryOnEscape means whether or not you keep your inventory if you leave the dungeon without an end sign, e.g. with /dxl leave. The old "keepInventory" still works, it contains Enter, Escape and Finish.
* Added MythicMobs support to mob trigger: Just use the same name that you put into your MM config file.
* Bugfixes: No motivation to list them :P

### 0.9.5
* Added MythicMobs support: Added a new sign that works exactly like the [Mobs] sign, but it spawns MythicMobs.
* Fixed edit mode
* Players didn't get creative mode in edit mode.

### 0.9.4
* Some more UUID compatibility
* Forgot about some situations where player data is stored. Fixed it.
* Fixed portal bug
* DXL portals are now usable, again!

### 0.9.3
* Wrote an NMS handler: Adds backwards compatibility to 1.7.8 and higher.

### 0.9.2
* Updated a lot of deprecated code
* This will guarantee it to work with future updates without huge changes.
* Added UUID support
* Invited players are now stored by their UUID.

### 0.9.1
* Emergency fix: /dxl edit was broken in 0.9

### 0.9
* Removed Spoutcraft support: Spoutcraft hasn't been updated since 1.6.4, so it's useless to support it.
* Added lives: Players had infinite tries to succeed in a dungeon, so I added a way to make them fail. Check it with /dxl lives <player> and configure it with initialLives: <int>.
* Added possibility to keep inventory in dungeons: You can now configure whether players keep their inventory and play a dungeon with their own stuff or if they get classes. Just change keepInventory: <boolean>.

### 0.8.4
* Update to CraftBukkit 1.8.4-1.8.7.

### 0.8.3
* Update to CraftBukkit 1.8.3.

### 0.8.2
* Update to CraftBukkit 1.8.