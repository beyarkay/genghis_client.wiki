# Output: `move.json`

Once you've used the information in [the game object] to decide what 
you want to do, you need to specify that move to the Genghis System. 
You do that by writing to a file names `move.json`

In the `move.json` file, you (usually) need to define what action
you want to take, and in which direction you want to take that 
action.

## Examples - Direction
For example, to move/walk your bot upwards one cell, you would write
a `move.json` that looks like this:

```json
{
    "action": "walk",
    "direction": "u"
}
```
Which would result in Bot A moving like this:
```txt
---------------------                    --------------------- 
|   |   |   |   |   |                    |   |   | A |   |   | 
---------------------                    --------------------- 
|   |   | A |   |   |         =>         |   |   |   |   |   | 
---------------------                    --------------------- 
|   |   |   |   |   |                    |   |   |   |   |   | 
---------------------                    --------------------- 
```


Or, to move your bot up and left one cell:
```json
{
    "action": "walk",
    "direction": "u"
}
```
Which would result in Bot A moving like this:
```txt
---------------------                    --------------------- 
|   |   |   |   |   |                    |   |   |   | A |   | 
---------------------                    --------------------- 
|   |   | A |   |   |         =>         |   |   |   |   |   | 
---------------------                    --------------------- 
|   |   |   |   |   |                    |   |   |   |   |   | 
---------------------                    --------------------- 
```

All in all, you can move in any of the 8 directions that take you
to a cell directly adjacent to your current position (as long as 
you don't hit walls or other bots). Below you can see Bot A, 
as well as the direction required to move into each cell:

```txt
-----------------------
|   | lu | u | ru |   |
-----------------------
|   | l  | A |  r |   |
-----------------------
|   | ld | d | rd |   |
-----------------------
```
Note that the order of the characters does *not* matter. For instance this:
```json
{
    "action": "walk",
    "direction": "ul"
}
```
Is exactly the same as this:
```json
{
    "action": "walk",
    "direction": "lu"
}
```

## Collecting Coins, Travelling through Ports

Picking up coins or moving through ports is as simple as walking into them.
The Genghis System will add the coin to your inventory or take care of moving
you onto the next battleground.

For example, if Bot A and the port to battleground 2 were positioned like so:
```txt
---------------------
|   |   |   |   |   |
---------------------
|   |   | A |   |   |
---------------------
|   | 2 |   |   |   |
---------------------
```
Then Bot A could write the following at their `move.json` in order to walk
down and left into the port:
```json
{
    "action": "walk",
    "direction": "ld"
}
```
This will result in Bot A being removed from the current battleground and
spawned in on Battleground 2. The exact spawn location is determined by
the battleground creator.

Picking up a coin is identical. Just walk into it and the Genghis System
will sort out the rest.

## Examples - Action

You can do more than just walk around though. Your possible options are:
* `walk` - move into one of the adjacent 8 cells
* `attack` - Deal damage to a bot in one of the adjacent 8 cells
* `drop` - Drop a coin that is in your inventory onto one of the 
        adjacent 8 cells
* `hop` - 'hop' two cells in one of the 8 directions, but you must forfeit
        a coin from your inventory that will remain on the cell you hopped
        from

Lets go through these

### Examples - `attack`
This explanation is a stub,
```json
{
    "action": "attack",
    "direction": "ul"
}
```

```json
{
    "action": "attack",
    "direction": "ld"
}
```

### Examples - `drop`
This explanation is a stub,
```json
{
    "action": "drop",
    "direction": "ul",
    "type": "b"
}
```

```json
{
    "action": "drop",
    "direction": "r",
    "type": "c"
}
```

### Examples - `hop`
This explanation is a stub,
```json
{
    "action": "hop",
    "direction": "ul",
    "type": "b"
}
```

```json
{
    "action": "hop",
    "direction": "r",
    "type": "c"
}
```

## Using `import json`
I highly recommend using the python library `json` to write your json file
with. It makes the entire process very easy.




