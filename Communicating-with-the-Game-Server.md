## Message Structure

The first message your AI should send looks like the following:

    {"TeamName": 'Name of your team',
     "Classes": [{ "CharacterName":  "Name of your character", "ClassId": "classId"},
                 { "CharacterName":  "Name of your character", "ClassId": "classId"},
                 { "CharacterName":  "Name of your character", "ClassId": "classId"}]}

In return, you will be sent

    {"Id": 'id number for your team',
     "TeamName": 'Name of your team',
     "Characters": ["list of character jsons (see below for more info)"]}

Every message sent by your AI afterwards should be in the following format:

    {"TeamName": 'id number for your team',
     "Actions": ["list of actions"]}

## Actions

There are different kinds of action jsons:

### Move
    {"CharacterId": "id of character doing action",
     "Action": "Move",
     "TargetId": (id of character to cast spell)}
or
    {"CharacterId": "id of character doing action",
     "Action": "Move",
     "Position": (tuple of x, y position)}

### Attack
    {"CharacterId": "id of character doing action",
     "Action": "Attack",
     "TargetId": (id of character to attack)}
### Cast
    {"CharacterId": "id of character doing action",
     "Action": "Cast",
     "TargetId": (id of character to cast spell)",
     "AbilityId": (id of the spell to cast)}

## Character json

This is an example of what a character json will look like

            "Characters": [
                {
                    "ClassId": "Druid",
                    "Debuffs": [
                        {
                            "Attribute": "Stunned",
                            "Target": 1,
                            "Change": -1,
                            "Time": 0
                        },
                        {
                            "Attribute": "Armor",
                            "Target": 1,
                            "Change": -10,
                            "Time": 4
                        }
                    ],
                    "Abilities": {
                        "0": 7, # 7 turn cooldown!
                        "3": 0,
                        "4": 0,
                        "13": 0
                    },
                    "Casting": {
                        "AbilityId": 3,
                        "CurrentCastTime": 1
                    },
                    "Name": "Druid",
                    "Attributes": {
                        "AttackRange": 1,
                        "MovementSpeed": 1,
                        "SpellPower": 0,
                        "Health": 1000,
                        "Rooted": 0,
                        "Stunned": -1,
                        "Silenced": 0,
                        "Armor": 20,
                        "MaxHealth": 1000,
                        "Damage": 60
                    },
                    "Position": [
                        2,
                        2
                    ],
                    "Buffs": [],
                    "Id": 1
                },
