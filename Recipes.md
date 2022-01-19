# Recipes

For the list of recipes from the game's code, see [here](https://github.com/BalaM314/Untitled-Electron-Game/blob/main/code/vars.ts#L94)

### A note on speed

The most common unit is "belt", meaning a recipe outputs enough items to saturate 1 belt. In the game's code, a recipe's duration is specified in frames. 

1 belt = 2 items/second

1 item/second = 1/60 items/frame

## List of recipes

### Furnace

base_coal_ore -> base_coal 1/2 belts

base_iron_ore -> base_iron_ingot 1/2 belts

base_copper_ore -> base_copper_ingot 1/2 belts

### Alloy Smelter

base_iron_ingot + base_coal -> base_steel_ingot 1/8 belts

### Wiremill

base_copper_ingot -> base_copper_wire 1/4 belts

### Compressor

base_iron_ingot -> base_iron_plate 1/2 belts

base_steel_ingot -> base_steel_plate 1/2 belts

### Lathe

base_iron_rod -> base_iron_plate 1/2 belts

base_steel_rod -> base_steel_plate 1/2 belts

### Assembler

base_copper_wire + base_iron_plate -> base_stator 1/4 belts

base_copper_wire + base_steel_rod -> base_rotor 1/4 belts

base_stator + base_rotor -> base_motor 1 belt