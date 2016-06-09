_Scripts_ are an upcoming feature in DungeonsXL 0.12.

***

1. [Announcements](#announcements)
2. [Classes](#classes)
3. [Mobs](#mobs)
4. [Signs](#signs)

***

## Announcements
Announcements are chat messages that pop up from time to time (you can adjust the interval in the main config). If a player clicks at the message, a menu pops up.

![Announcer GUI](http://feuerstern.bplaced.net/ressourcen/DXLSigns/AnnouncerGUI.png)

The player can join a group by clicking at its button. If enough players join the announced game, it gets scheduled. The players see a progress bar and can join and leave at will until the time is over.

![ProgressBar](http://feuerstern.bplaced.net/ressourcen/DXLSigns/ProgressBar.png)

```
description:
  - "&6====================================================="
  - "&2Insert witty text to explain the announced game here..."
  - "&6====================================================="
# The name of a map if multiFloor is false, the name of a dungeon if multiFloor is true.
identifier: TEST
# If the dungeon to play has multiple floors.
multiFloor: false
# The game starts automatically thirty seconds after the minimum requirements are fulfilled.
minGroupsPerGame: 2
minPlayersPerGroup: 1
maxGroupsPerGame: 4
maxPlayersPerGroup: 4

```

## Classes
```
items:
  - 261,1
  - 262,128
  - 268,1
  - 298,1
  - 299,1
  - 300,1
  - 301,1
  - 364,3
  - 363,10
dog: true
```

## Mobs
Besides support for multiple external custom mob plugins, _DungeonsXL_ also has its own custom mob system. Just create a 

```
# Type of the Mob
type: Skeleton
# Health
maxHealth: 100
# Head-item
itemHelmet: 310
# Chest-item
itemChestplate: 310
# Legging-item
itemLeggings: 310
#Feet-item
itemBoots: 310
# Hand-item
itemHand: 310
# If the Mob is a Wither skeleton (only available if Type: Skeleton)
isWitherSkeleton: true
# Which type of Ocelot an Ocelot is (only available if Type: Ocelot) // BLACK_CAT, RED_CAT, SIAMESE_CAT, WILD_OCELOT
ocelotType: BLACK_CAT
# Items that are dropped by the Mob upon death
drops:
  1:
    # Item-Id
    id: 35
    # Item-Data (As sample for colored wool)
    data: 9 
    # Count (default 1)
    amount: 2
    # Enchantments
    enchantments:
      # Enchantment + Level
      - DAMAGE_ALL 2
      - DURABILITY 10
      # Item name
    name: 'The wool'
    # Item description (Split multiple lines with '//')
    lore: 'Finest wool!//Very fine!'
    # Drop Chance (0-100) (default 100)
    chance: 50
  2:
    id: 276
    enchantments:
      - DAMAGE_ALL 5
      - DURABILITY 10
    name: 'Destroyer'
    lore: '10 Dmg'

```

## Signs
```
0:
  - "[Mob]"
  - "Zombie"
  - "4,4"
  - "D 4"
1:
  - "[Mob]"
  - "Spider"
  - "0,1"
  - "D 4"
```