## Setting up your AI

After making sure everything works, you should start writing your own AI. Inside mm22/clients you'll find a directory called "default". Make a copy of "default" and rename it. You'll write all of your code in the file "test_client.py" within that new directory.

When running gamerunner, run `python2 gamerunner.py -c [NAME], where NAME is whatever you called your copy of "default".

## Tips For When You Design Your AI

Firstly, I would check out how the game works in **Rules of the Game**. Then check out **Character Descriptions** to start thinking of what kind of team and strategy you want to use.

Now lets take a look at client.py. You'll be concerned with two functions: initialResponse() and processTurn(serverResponse). The initialResponse function is simply used to tell the game which characters you're using on your team. Make sure the character names are at most twelve characters long and that the class IDs match those of the classes you want to use.

The processTurn function is where all of your AI's logic is implemented. Using the information given to you by the server each turn, your AI must decide what commands to issue to each of your characters. Check out the default client and try to understand how it works.

Here is a small list of helper function for you! The rest you will have to write your own code!

* **How can I check if my character is in attack range?**

There is a function in character called `in_range_of(self, target, map)`

* **How can I check if my character is in ability attack range?**

There is a function in character called `in_ability_range_of(self, target, map, ability_id)`

* **How can I check if my character can use a certain ability?**

There is a function in character called `can_use_ability`