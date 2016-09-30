We provide a web visualizer for the log.json so it is easier to see what is happening.

In order to view it, you must do the following:

* Navigate to src/webVis and run `python2 -m SimpleHTTPServer`
* In a new terminal, navigate to the top directory in mm22 and run `python2 websocket_server.py`
* As long as you keep these two running! You never have to rerun anything.
* Then you should be able to navigate to [http://localhost:8000/](http://localhost:8000/) to view the game!

### Viewing Player's Stats in the Visualizer
* There are two modes to view the characters' stats: Single and Multi 
* Single: View the numerical values of a single player's attributes.  Switch players by clicking on a player's sprite.
* Multi: View the health and buff/debuff status of all attributes of all players
* Switch views by clicking on "Single" or "Multi" on the bottom right corner
