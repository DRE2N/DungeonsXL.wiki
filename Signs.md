# Signs

## Global signs
Bei DungeonsXL gibt es Schilder, die in der Hauptwelt Deines Servers platziert werden und Spielern das Bilden von Partys erlauben, damit sie den Dungeon looten können.

Ein Gruppenschild besteht aus diesen Zeilen:

![[DXL] / Group / TEST / 1,3](http://feuerstern.bplaced.net/ressourcen/DXLSigns/Group.png)

Die dritte Zeile beinhaltet den Namen des Dungeons oder, wenn nur ein Floor gespielt werden soll, der einzigen Map. Die letzte Zeile definiert die Anzahl der Gruppen, die maximal zeitgleich spielen können, die Anzahl der Spieler in einer Gruppe und, wenn man noch eine weitere Variable hinzufügt, ob es sich um einen ganzen Dungeon (Multi-Floor-Dungeon; MFD) oder nur eine Map (Single-Floor-Dungeon; SFD) handelt. Will man also ein Gruppenschild für einen MFD erstellen, so ist die letzte Zeile z.B. "3,4,+", im Falle eines SFDs schlicht "3,4".

Anstatt den Befehl nutzen zu lassen, kann man auch ein Leave-Schild neben das Portal setzen.

![[DXL] / Leave](http://feuerstern.bplaced.net/ressourcen/DXLSigns/Leave.png)

## Edit signs
In the edit mode you can place different signs with different functions executed when they are triggered. They won't appear in game mode.
The first line determines the type. The two lines in the middle contain additional values. The bottommost line contains the triggers executing the sign functions.

Each dungeon needs at least these signs:

* lobby
* ready
* start
* end

***

![Lobby Sign](https://dl.dropboxusercontent.com/u/16240159/Minecraft/DungeonsXL/Lobby.png)

Creates a lobby spawn point

***

![Ready Sign](https://dl.dropboxusercontent.com/u/16240159/Minecraft/DungeonsXL/Ready.png)

Creates a "Ready" Sign, which, after choosing the class in the lobby, has to be triggered / klicked to start the dungeon.

***

![Leave Sign](https://dl.dropboxusercontent.com/u/16240159/Minecraft/DungeonsXL/Leave.png)

With this Sign you can leave the Dungeon and the Group.

***

![Start Sign](https://dl.dropboxusercontent.com/u/16240159/Minecraft/DungeonsXL/Stasrt.png)

This sign sets the Startpoint of the Dungeon. When every Player is ready, they will be teleported there.

***

![End Sign](https://dl.dropboxusercontent.com/u/16240159/Minecraft/DungeonsXL/End.png)

When each player of the group triggered this sign, the players finish the dungeon.

***

![Floor Sign](http://feuerstern.bplaced.net/ressourcen/DXLSigns/Floor.png)

Wird dieses Schild ausgelöst, z.B. durch Berührung durch jeden Spieler, so ist der Floor geschafft und der Spieler wird in den nächsten Floor teleportiert. Wird in der zweiten Zeile kein Floor spezifiziert, so wird der Spieler in einen zufälligen Floor aus der Liste in der Konfigurationsdatei des Dungeons teleportiert, solange die floorCount-Zahl noch über 0 ist.

***

![Classes Sign](https://dl.dropboxusercontent.com/u/16240159/Minecraft/DungeonsXL/Classes.png)

Creates the class signs. Only one sign is needed. The classes will be expanded infinitely to the right. If there is not enough space for all signs, you can create a second sign.

***  
***

![Cmd Sign](http://feuerstern.bplaced.net/ressourcen/DXLSigns/Cmd.png)

Dieses Schild benötigt [CommandsXL](https://github.com/DRE2N/CommandsXL). Dieses Schild führt einen CXL-Command aus, wobei die zweite Zeile den Befehlsnamen spezifiziert und die dritte die Verzögerung bis zur Ausführung und den Modus ausführt: Die Befehle können von der Konsole ("console"), als Operator ("op") oder einfach mit den Rechten des Spielers ("defaukt") ausgeführt werden.

***

![Mob Sign](https://dl.dropboxusercontent.com/u/16240159/Minecraft/DungeonsXL/Mob.png)
![MM Sign](http://feuerstern.bplaced.net/ressourcen/DXLSigns/MythicMobs.png)

Creates a Mob-Spawnpoint. As of v0.9.5, DungeonsXL supports MythicMobs. Triggers and permissions are faithful to  the built in (custom / vanilla) mobs feature.

<table>
  <tr>
    <td>1</td><th>[Mob]</th><td></td>
  </tr>
  <tr>
    <td>2</td><th>Type</th><td>The type of the Mob. You can use custom mobs from the dungeonconfig.</td>
  </tr>
  <tr>
  <td>3</td><th>Delay,Count</th><td>The Delay determines, how long it takes for the next mob to spawn (in sec.). The Count determines, how many mobs are spawned altogether.</td>
  </tr>
  <td>4</td><th>Trigger</th><td></td>
  </tr>
</table>

***

![Msg Sign](https://dl.dropboxusercontent.com/u/16240159/Minecraft/DungeonsXL/Msg.png)

Shows a Message, that was set before.

<table>
  <tr>
    <td>1</td><th>[Msg]</th><td></td>
  </tr>
  <tr>
    <td>2</td><th>ID</th><td>The ID of the message. It can be defined in the config.yml or via /dxl msg</td>
  </tr>
  <tr>
  <td>3</td><th></th><td></td>
  </tr>
  <td>4</td><th>Trigger</th><td></td>
  </tr>
</table>

***

![Place Sign](https://dl.dropboxusercontent.com/u/16240159/Minecraft/DungeonsXL/Place.png)

Allows placing of Blocks on this position.

<table>
  <tr>
    <td>1</td><th>[Place]</th><td></td>
  </tr>
  <tr>
    <td>2</td><th>BlockID</th><td>[Optional] The Block ID of the Block, that can be placed here</td>
  </tr>
  <tr>
  <td>3</td><th>?</th><td>[Optional] The Side of the Block, to that the Block can be placed?</td>
  </tr>
  <td>4</td><th></th><td></td>
  </tr>
</table>

***

![Checkpoint Sign](https://dl.dropboxusercontent.com/u/16240159/Minecraft/DungeonsXL/Checkpoint.png)

Creates a Checkpoint.
If you die, you will automatically get to the latest Checkpoint, otherwise to the Startpoint.

***

![Chest Sign](https://dl.dropboxusercontent.com/u/16240159/Minecraft/DungeonsXL/Chest.png)

All Chest around this Sign become "Reward-Chests". When you open those Chests in a Dungeon, the content will be added to the "Reward-Inventory", which you receive upon finishing the Dungeon.

***

![Trigger Sign](https://dl.dropboxusercontent.com/u/16240159/Minecraft/DungeonsXL/Trigger.png)

Can Trigger other signs.
Triggers all signs, that have defined this sign as Trigger

<table>
  <tr>
    <td>1</td><th>[Trigger]</th><td></td>
  </tr>
  <tr>
    <td>2</td><th>ID</th><td>The Trigger-ID. All Signs, that have set this Sign as Trigger (through "T id"), will be triggered when this sign is triggered. If you leave this line empty, the next available ID will automatically be found.</td>
  </tr>
  <tr>
  <td>3</td><th></th><td></td>
  </tr>
  <td>4</td><th>Trigger</th><td></td>
  </tr>
</table>

***

![Redstone Sign](https://dl.dropboxusercontent.com/u/16240159/Minecraft/DungeonsXL/Redstone.png)

Turns into a Redstone block, that provides redstone power.  
In addition it can be delayed and also repeated.

<table>
  <tr>
    <td>1</td><th>[Redstone]</th><td></td>
  </tr>
  <tr>
    <td>2</td><th>Delay</th><td>[Optional] Delay of the Redstone output in Repeatersteps. 1 = like normal repeater, 4 = like full repeater, 10 = 1 sec, 600 = 1 min</td>
  </tr>
  <tr>
  <td>3</td><th>Repeating</th><td>[Optional] Count of the repeats of the output. The Delay determines the time between the outputs. Empty = No repeats (permanent power), 0 = Infinite repeating</td>
  </tr>
  <td>4</td><th>Trigger</th><td></td>
  </tr>
</table>

_**Protipp:** With adding ",x" to the Delay, you can also set the power-on time while repeating to x repeatersteps. Otherwise it is as long as the Delay._

***

![Block Sign](https://dl.dropboxusercontent.com/u/16240159/Minecraft/DungeonsXL/Block.png)

Transforms into a Block.

<table>
  <tr>
    <td>1</td><th>[Block]</th><td></td>
  </tr>
  <tr>
    <td>2</td><th>Off-Blockid/Name,Blockdata</th><td>The Blockid or name of the Block, and [optional] blockdata of the Block, that appears before being triggered.</td>
  </tr>
  <tr>
  <td>3</td><th>On-Blockid/Name,Blockdata</th><td>The Blockid or name of the Block, and [optional] blockdata of the Block, that appears after being triggered.</td>
  </tr>
  <td>4</td><th>Trigger</th><td></td>
  </tr>
</table>

_**Tipp:** To find out BlockId and Blockdata of a Block, rightclick it with a stick!_

***

![Interact Sign](https://dl.dropboxusercontent.com/u/16240159/Minecraft/DungeonsXL/Interact.png)

Transforms into a clickable sign:

![Interact Sign after](https://dl.dropboxusercontent.com/u/16240159/Minecraft/DungeonsXL/InteractShow.png)

<table>
  <tr>
    <td>1</td><th>[Interact]</th><td></td>
  </tr>
  <tr>
    <td>2</td><th>ID</th><td>Signs that have this ID marked as their Trigger through "I id", will be triggered upon clicking this sign.</td>
  </tr>
  <tr>
  <td>3</td><th>Text</th><td>The Text that will appear on Top</td>
  </tr>
  <td>4</td><th>Text</th><td>The Text that will appear on Bottom</td>
  </tr>
</table>

***

# Trigger

To trigger most of these signs, they need a Trigger. It is determined in the Bottom line of a sign. This explains all available Triggers:

***

![Distance Trigger](https://dl.dropboxusercontent.com/u/16240159/Minecraft/DungeonsXL/Distance.png)

**D**istance  
Sign will be triggered when a player is within the defined radius of Blocks. In this case it would be 15 Blocks.

***

![Redstone Trigger](https://dl.dropboxusercontent.com/u/16240159/Minecraft/DungeonsXL/RedTrigger.png)

**R**edstone  
Sign will be triggered when the Block below it receives Redstone power. Is the Sign placed on the side of a block, that will be used as receiver.

***

![Sign Trigger](https://dl.dropboxusercontent.com/u/16240159/Minecraft/DungeonsXL/SignTrigger.png)

**T**riggersign  
Sign will be triggered upon triggering the Triggersign with the ID 1.

***

![Interact Trigger](https://dl.dropboxusercontent.com/u/16240159/Minecraft/DungeonsXL/InteractTrigger.png)

**I**nteract  
Sign will be triggered, when the Interact sign with the ID 1 is clicked.

***

![Use Item Trigger](https://dl.dropboxusercontent.com/u/16240159/Minecraft/DungeonsXL/UseItem.png)

**U**se Item  
Sign will be triggered when a player uses the Item "Scroll" with a rightclick. The name of the item may be the name of a minecraft item, of a book, or of a renamed item. 

***

![Mob Death Trigger](https://dl.dropboxusercontent.com/u/16240159/Minecraft/DungeonsXL/MobTrigger.png)

**M**ob  
Sign will be triggered when the mob "Boss" was killed. The name of the mob may be the type (as sample "zombie"), or the name of a custom mob from the config.yml

***
### Multiple Triggers

![Multiple Triggers](https://dl.dropboxusercontent.com/u/16240159/Minecraft/DungeonsXL/ManyTriggers.png)

A sign can have multiple triggers, seperated with a comma. Important: Only if all Triggers are triggered, the sign becomes active. In this sample that would mean: Only if a player was within the radius of 15 Blocks, redstone power is received, the mob "Boss" is dead and the Triggersign 2 was triggered, this sign becomes active.

If there is no Trigger declared, the sign becomes active instantly.
_Exception_: The signs Ready, Leave and End become Interact signs, that are triggered through clicking.

### Disable Signs

Signs with Redstone and/or Triggersign trigger can be disabled, through disabling the redstone power that has triggered it.  
Now the sign is inactive until it receives power again.

### Playerspecific triggers

Playerspecific triggers are those, in that only a single player may be involved. They include Distance, Interact and Use Item triggers. With one of these as only trigger, the sign will only be triggered for the involved player. Only he has reached that Checkpoint or receives that message.
Sample: A message, that will be triggered through distance. The message appears only for the players, that ar within the given radius.

Of course the other players can still trigger that sign afterwards.

_© 2012-2013 Frank Baumann & Milan Albrecht, all rights reserved_