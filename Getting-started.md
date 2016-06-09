# Addons and connected plugins
Even though DungeonsXL is standalone, you will achieve the best experiences if you use some of this plugins:

### [CommandsXL](https://github.com/DRE2N/CommandsXL)
CommandsXL unleashes a lot of the potential of DungeonsXL through the possibility to create command signs that use the CXL API to execute commands.

### [Citizens](http://dev.bukkit.org/bukkit-plugins/citizens/), [MythicMobs](https://www.spigotmc.org/resources/mythicmobs.5702), [InsaneMobs](http://dev.bukkit.org/bukkit-plugins/insanemobs/) and [CustomMobs](https://www.spigotmc.org/resources/custommobs.7339/)
These plugins allows you to create much more sophisticated mobs than DungeonsXL is able to provide itself. You can register any custom mob plugin that provides a spawn command with world, coordinates and some kind of identifier, though, in the [main config](main-configuration).

### [RPGMe](https://www.spigotmc.org/resources/rpgme.7857)
_Upcoming_

### [BetonQuest](https://www.spigotmc.org/resources/betonquest.2117)
_Upcoming_

### [Factions](https://www.spigotmc.org/resources/factionsone.9249)
_Upcoming_

### Integrations
Besides that, DungeonsXL integrates with [Vault](http://dev.bukkit.org/bukkit-plugins/vault) to support the permission system of [PermissionsEx](http://dev.bukkit.org/bukkit-plugins/permissionsex) and the economy system of [CraftConomy](https://www.spigotmc.org/resources/craftconomy.2395). Other permission or economy plugins might work if they support Vault, but they are completely unsupported.

# The first dungeon

## Creation
First of all, you should create a first dungeon map to start.

The command _/dxl create {map name}_ will create a new flat world where you can build the structures you desire to be inside your dungeon. The player who created the new map will instantly be teleported to the map spawn.

You can always leave a dungeon map (or, precisely: A dungeon player group) with _/dxl leave_. A player who leaves a dungeon gets his old inventory, potion effects, levels, game mode etc. back.

### Importing maps
Of course, you do not have to build a new map. Just copy any map you want as a DXL map to _DungeonsXL/maps/_; DungeonsXL will find and recognize it.

### Editing the map
If you want to work on an existing map, just type in _/dxl edit {map name}_. You can see a list of all existing maps with _/dxl list_. If a player edits a map, he gets creative mode, the inventory is saved and cleared and all commands are denied unless the player has the permission node _dxl.bypass_. Therefore, a player who is editing a dungeon map is **unable to interact with the main worlds of the server**. This is quite useful if you want to provide a possibility to build in creative mode without the need to grant dangerous permissions.

Block structures are not the only thing to prepare in the edit mode. You can also setup the details of the game experience, like where the players spawn, checkpoints, enemy spawn points and so on. This can be done with signs with special codes. The signs will disappear when players play the game, though, so you do not have to worry about hiding them. A list of all sign codes is available [here](signs).

A player is allowed to edit a map if he has the permission node _dxl.edit_ or if he is explicitely invited to work on a map. To invite a player, run the command _/dxl invite {player name} {map}_.

## Setting up the details of the game
### Signs
If you have built a map, you will probably want to add some game mechanics like defining spawn points of the players, NPC enemies and maybe the position of the end of the dungeon. Things like that can be done with edit signs.

The concept of edit signs is quite simple if you get used to using them: Their goal is to define:

**...what happens...**

The first line of the sign defines the type of the sign. The second and the third line contain information to handle the details of "what happens". A list of all signs is available [here](signs#edit-signs).

**...where...**

The position where you place the sign is the position where the actions defined by the sign will happen.

**...under which circumstances.**

The fourth line of each sign (except some exceptions ;) ) contains one or more triggers. A trigger is a condition which must be fulfilled before the action defined in the first lines happens. Common examples are distance triggers that trigger their sign if a player walks more or less close to it or mob triggers that require PvE kills. A list of all triggers is available [here](signs#triggers).

## Entering the dungeon
A dungeon can be entered through multiple different ways. The principle is always the same, though:

1. The players setup a group. This may be skipped if one player wants to play the dungeon alone.
2. Multiple groups form a game. This may be skipped if one group wants to play the dungeon without competition.
3. The group(s) enter the dungeon lobby.
4. There, they choose a class and their equipment. If this is done, they enter the actual game area.
5. The game starts.

### Sign and portal


### Command


### Announcer
A global announcer repeatingly continually invites all players or all players who are on a specific map to join a game. Read more [here](scripts#announcements) for details.

### Testing without reward
You can test a dungeon without rewards by using the test game type. A test game can be started with /dxl test while the command sender is in a dungeon lobby.

## ADVANCED: Multi floor dungeons (MFDs)
Creating one is as simple as creating a dungeon configuration. You can then join an MFD with /dxl play d [dungeon] or with a group sign with the + attribute.

## ADVANCED: Game types
_TO DO_

# API
