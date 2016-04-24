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
     "characters": ["list of action jsons"]}

Action json's look like

    {"charId": "id of your character",
     "action": {"

