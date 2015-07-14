### Welcome to the DungeonsXL wiki

DungeonsXL is a plugin for CraftBukkit.

It adds the possibility to create custom dungeons or adventure maps with ease.

**Fine, so how does it work?**

#### Commands

* /dungeonsxl,dxl - main command. If you do not enter any arguments, help page 1 will show up.
* /dungeonsxl,dxl help <page> - shows a specific help page to you
* /dungeonsxl,dxl create <name> - creates a new dungeon
* /dungeonsxl,dxl save - saves the current dungeon
* /dungeonsxl,dxl leave - lets you leave the current dungeon
* /dungeonsxl,dxl escape - lets you eaves the current dungeon without saving
* /dungeonsxl,dxl edit <name> - teleports you into an existing dungeon in edit mode and sets you to creative mode sothat you can edit it
* /dungeonsxl,dxl portal - creates a portal that leads into a dungeon
* /dungeonsxl,dxl deleteportal - deletes the portal you are looking at
* /dungeonsxl,dxl chat - makes you join the chat channel of you dungeon
* /dungeonsxl,dxl chatspy - toggles chatspy sothat you can read what those who play a dungeon write
* /dungeonsxl,dxl list - lists all dungeons
* /dungeonsxl,dxl invite <player> <dungeon> - invites a player to edit a dungeon
* /dungeonsxl,dxl uninvite <player> <dungeon> - removes an invitation
* /dungeonsxl,dxl msg <id> - shows a message
* /dungeonsxl,dxl mesg <id> <msg> - edits a message
* /dungeonsxl,dxl test <dungeon> - lets you test a dungeon without the need of a portal
* /dungeonsxl,dxl lives <playrt> - show the lives a player has left
* /dungeonsxl,dxl reload - reloads configuration and save files

#### Permissions
Permissions are faithful to command argument one: Simply use dxl.<argument>. This commands do not have a node, though:

* /dxl escape
* /dxl leave
* /dxl chat
* /dxl list
* /dxl lives

Note that you can edit dungeons even if you do not have permission to do so if you are invited.

#### Compatibilty

_Server_

* CraftBukkit for Minecraft 1.8.4 - 1.8.7
* CraftBukkit mods like Spigot or SportBukkit for the same version

_Java_

* 7 and higher

_UUIDs_

* Not supported, but it's not that important.

_Known incompatibilities_

* Towny



First of all,
Further informations and details to the creation of Dungeons can be found on the following pages:

* [**Main Configuration**](https://github.com/DieReicheErethons/DungeonsXL/wiki/Main-config-(EN\)  
The Main Configfile of DungeonsXL. It contains different preferences and configurations, that can be used as fallback to missing preferences of the individual Dungeons.

* [**Dungeon Configuration**](https://github.com/DieReicheErethons/DungeonsXL/wiki/Dungeon-config-(EN\)  
The Dungeon configfile every Dungeon has. It contains individual preferences, but also messages, invited players, custom mobs, etc.

* [**Signs**](https://github.com/DieReicheErethons/DungeonsXL/wiki/Signs)  
The different Signs, that can be placed to spawn mobs, etc.

* [**Commands**](https://github.com/DieReicheErethons/DungeonsXL/wiki/Commands-%5BEN%5D)  
Commands to create, edit, leave, etc. and their permissions and descriptions.