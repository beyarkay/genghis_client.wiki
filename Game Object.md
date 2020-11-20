# The Game Object

The game object is where you can find all the important information about the game so that your bot can make a good move.

The game object contains things like:
* A list of every bot in the game
* A list of every battleground in the game
* A description of how the battlegrounds connect to each other with ports
* How long the game has been going on for, and other basic game information

## Quick Start

Make sure your script at the very least includes these lines at the top, in order to read in the game object:

```python
import pickle
import sys
sys.path.append(sys.argv[1])
import util

def main():
    with open("game.pickle", "rb") as gamefile:
        game = pickle.load(gamefile)
    
    # ... Your game logic goes after this
```

### Getting a list of all the bots

Accessing every bot in the game (this list is not sorted):
```python
all_the_bots = game.bots 
```

Get the upper-case character that represents the bot at index 0 in the `game.bots` list:
```python
my_bot = game.bots[0]
icon_of_the_zeroth_bot = my_bot.bot_icon  # This will be a character like 'A', 'B', 'C', ..., 'Z'
```

When a bot's script is executed by the Genghis server, the stdout and the stderr can be retrieved like so:
```python
my_bot = game.bots[0]
bots_std_out = my_bot.stdout # This will contain anything your bot printed while being run by the server
bots_std_err = my_bot.stderr # This will contain any errors produced by your bot while being run by the server
```

The `move_dict` of any bot's _previous_ turn is also stored, and can be accessed like so:
```python
my_bot = game.bots[0]
my_bots_move_dict = my_bot.move_dict
```
The `move_dict` is formatted exactly like you would expect, for example:

```
{
    "action": "walk", 
    "direction": "ru"
}
```

A list of the coins owned by any bot is also accesible. Note that each item in the list is a `Coins` object, explained later.
```python
my_bot = game.bots[0]
my_bots_coins = my_bot.coins
```

Each bot also has a method `.to_dict()` that will return a python dictionary with all of the information about the bot as key-value pairs. For example

```python
my_bot = game.bots[0]
my_bot_as_a_dictionary = my_bot.to_dict()
```
The above code would result in a dictionary that looks something like this:
```
{                                                                    
  "game_dir": "games/2020-11-10T02:52:25.301462",
  "username": "andy",
  "bot_path": "games/2020-11-10T02:52:25.301462/andy/template_bot.py",
  "abbreviations": ["A"],
  "bot_url": "https://people.cs.uct.ac.za/~KNXBOY001/genghis_client/template_bot.py",
  "name": "template bot",
  "coin_icon": "c",
  "bot_icon": "C",
  "stderr": "",
  "stdout": "Making motion GREEDY, bot is at (3, 14)",
  "move_dict": {"action": "walk", "direction": "ru"},
  "coins": [{"originator_icon": "C", "value": 3}],
}
```




