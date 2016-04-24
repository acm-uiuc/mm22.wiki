First message your AI should send looks like the following:

    {"teamName": 'Name of your team',
     "classes": [{ "characterName":  "Name of your character", "classId": classId},
                 { "characterName":  "Name of your character", "classId": classId},
                 { "characterName":  "Name of your character", "classId": classId}]}

In return, you will be sent

    {"id": 'id number for your team',
     "teamName": 'Name of your team',
     "characters": ["list of character jsons (see character for more info)"]}

Every other message after should be in the following format

    {"id": 'id number for your team',
     "actions": ["list of actions"]}

There are different kinds of action jsons:

    {"characterId": "id of character doing action",
     "action": "move",
     "target": (tuple of x, y position)}

    {"characterId": "id of character doing action",
     "action": "attack",
     "target": "id of character to attack"}

    {"characterId": "id of character doing action",
     "action": "cast",
     "target": "id of character to cast spell on (if no specified, defaults to self)",
     "spellId": }

