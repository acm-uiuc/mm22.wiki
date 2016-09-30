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