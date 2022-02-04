This is a guide to the controls and other features of Untitled Electron Game, to help new players get started.


## Settings

There is an option to enable the tutorial. Please don't do that, the tutorial sucks, use this instead until I add a proper one.

You can also disable "debug mode", which draws a grid on the screen. Personally I like it better on.

The rest of the options are self explanatory.

## In-game

There is no player or build queue currently.

Mobile devices are not supported, but touch screens are.(You need a keyboard to play the game currently)

### Controls

Nothing is rebindable yet, but all controls are accessible with a touchpad and keyboard.

The controls are simple:
* W/A/S/D to move
* Scroll up/down to zoom
* Hold shift for tooltips, and to move around faster
* Click or drag to place a building
* Use the number(and function) keys to select the building you want to place, or click the building on the toolbar.
* Use arrow keys to change the direction of placed buildings
* Press ".", ",", and "/" to change the variant of building. (ex. extractor length)
* To break a building, press 0 and click away. (You're technically placing air.)
* Ctrl+S to save locally
* Ctrl+Alt+S to save to a file
* Ctrl+Alt+O to load from a file

## Gameplay

The core of the game is automating the production of items: the most complicated one in the game is currently the motor. Items are made by buildings: for example, a Miner mines copper ore from a resource node, a Furnace smelts it into copper ingots, and a Wiremill shapes ingots into copper wire.

Items are transported around through conveyor belts(their texture is currently an arrow). The way they work is simple: buildings will automatically output to any belts facing away from them, and belts will input items to buildings.

### World generation

The world is procedurally generated. Most of the tiles are grass, with a few stone near resource nodes. As you go farther out, you'll get wave like terrain of stone and grass, with more resource nodes.

Resource nodes are important, because they produce ores, which are the base for all other items. There are three types, making coal, iron, and copper. You can place a miner on these nodes to extract their ore.

### Annoying things you might be confused about

Furnaces can only be placed on stone.

When building large automation chains, you might find that the buildings(and conveyors) aren't running 100% of the time. This is because of the way conveyors work stalling outputs. To fix this, you can use a chest as a buffer.