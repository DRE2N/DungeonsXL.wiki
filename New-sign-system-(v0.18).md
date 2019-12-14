This article explains the **[dungeon sign](signs) system** that will be added to the 0.18 update of DungeonsXL.

The new sign systems aims to make the actions of signs more predictable and standardized as well as to create a stable, supported API to easily create new ones through addons.

***
1. [Groups](#groups)
  * 1. [Button](#button)
  * 2. [Passive](#passive)
  * 3. [Rocker](#rocker)
  * 4. [Windup](#windup)
2. [List of signs by their group](#list-of-signs-by-their-group)
***

## Groups
API note: Each group is represented by an abstract class in the  de.erethon.dungeonsxl.api.sign package. The method DungeonSign#trigger(Player) is defined for every group, but may refer to different actions depending on the sign.

### Button
A sign that performs a specific action every time it is triggered. For example, a [classes sign](signs#classes) with the default [interact trigger](signs#interact-1) sets your class every time you punch it.

Operations:
```
public void trigger(Player) - =push(Player)
public void push() - When the button is pushed.
public void push(Player) - When the button is pushed (player-sensitive).
```


### Passive
_Passive signs_ don't do anything on their own. Their function is mostly to mark locations or blocks, like [lobby](signs#lobby) or [bed signs](signs#bed).

As the name says, passive signs don't have any operations.
```
public void trigger(Player) - Overridden with an empty method.
```

### Rocker
A sign that has a _deactivated_ and an _activated state_ and can switch between these two is called a _rocker_. For example, if a [door sign](signs#open-door) is activated, the door opens - if it is deactivated, the door closes. The state may be set for the whole game world or for the player who triggered the sign depending on the context.

Operations:
```
public void trigger(Player) - Activates the sign if it is not yet activated;
                              deactivates it if it is already activated.
public void activate() - Activates the sign for the game world.
public boolean activate(Player) - Activates the sign for the player.
                                  Returns true if successful.
public boolean deactivate() - Deactivates the sign for the game world.
public boolean deactivate(Player) - Deactivates the sign for the player.
                                    Returns true if successful.
public boolean isActive() - Returns if the sign is activated for the game world.
public boolean isActive(Player player) - Returns if the sign is activated
                                         for the player.
```

### Windup
A _windup sign_ is a sign with an attached task that does actions in a set interval _n_ times, like a [mob sign](signs#mob) that spawns _n_ mobs. It is similar to a rocker as it expires (=is deactivated).

Additional operations:
```
public double getIntervalSeconds() - Returns the interval time in seconds
public long getIntervalTicks() - Returns the interval time in ticks (20/s)
```

## List of signs by their group
_TO DO_