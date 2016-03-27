This changelog covers changes as of DungeonsXL Beta 0.8.2. [Earlier versions](https://github.com/DieReicheErethons/DungeonsXL) were maintained by the developers of _Die Reiche Erethons_.

# Upcoming
## Unconfirmed
* New features:
  * Integrations:
    * Support for CustomMobs
    * Support for EpicBoss

## Release
### 1.0 or earlier
* Code changes:
  * Complete player handling rewrite
  * Split larger methods
* New features:
  * Integrations:
    * Support for ItemsXL
    * Support for RPGme
    * Support for FactionsOne
    * Support for BetonQuest
    * Support for Citizens
  * Built-in support for German and French
  * GUIs (possibly in an addon!)
  * More dungeon requirements and rewards:
    * Permission requirement
    * Improve treasure inventory
  * Signs:
    * Start / lobby sign enhancements
    * Timer for ready signs
    * Drop
    * Lives modifier
    * Warp
    * Wait
  * Improve triggers
  * Commands:
    * Some more administration commands
* Bugfixes:
  * Fix [DSavePlayer bug with unknown items](../issues/20)
  * Fix [loot inventory bug](../issues/19)

## Beta
### 0.12 or earlier
* Code changes:
  * Performance tuning:
    * Copy files asynchronously
    * Load worlds asynchronously
  * Rewrite portals: Use PlayerMoveEvent instead to support different portal types
* New features:
  * Globally announce dungeons
  * Permission bridge: You may use "dxlgame_[world name]" or "dxledit_[world name]" as placeholders in permission systems like PermissionsEx to apply per world permissions for dungeon maps as of DXL 0.10. If you leave out "_[world name]", the nodes will be applied for every edit / game world
* Bugfixes:
  * Fix [portal direction bug](../issues/9)

### 0.11
[Available at SpigotMC](https://www.spigotmc.org/resources/dungeonsxl.9488/)

# History
## Beta
### 0.10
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