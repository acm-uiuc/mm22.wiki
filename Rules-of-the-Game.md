Welcome to World of Mechmania, this game is heavily inspired from World of Warcraft 3v3 Arenas. If you don't know what that is, do not fret!

### Overview of the Game

Your team of 3 characters (Warrior, Archer, Wizard, etc.) will be teaming up to kill another team of 3 characters. Your team must define a strategy using **Move**, **Attack**, or **Cast** in order to defeat the other team.

### The Map

The map is a **5x5** grid with 4 pillars as seen below.

![](https://github.com/acm-uiuc/mm22/blob/master/src/webVis/assets/Map.png)

### Character Stats

Each character has the following stats and what they represent:

* Health - Same as any game ever!
* Damage - This is the amount of damage done when using **Attack**
* SpellPower - Increases the damage, healing of any casted spell
* AttackRange - Attack Range, 0 is melee, 
* Armor - Damage removed from **Attacks**
* MovementSpeed - How many grids spaces can you move in one turn

### How Abilities work!

`
{   #1 melee stun 
        "StatChanges": [{
            "Target": 1,
            "Attribute": "Stunned",
            "Change": -1,
            "Time": 1
        }],
        "CastTime"  : 0,
        "Cooldown"  : 6,
        "Range"     : 0,
    },
`