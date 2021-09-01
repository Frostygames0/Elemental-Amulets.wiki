
## Preparations
1. You need any notepad that is capable of reading json files.
2. You need to understand JSON syntax.
3. You need to have a mod
## Creating and setting up a datapack
First of all, create a datapack. You can find how to create them [here](https://minecraft.fandom.com/wiki/Tutorials/Creating_a_data_pack),
then create another folder inside data folder, name it whatever you like(it’s your datapack’s id),
create folder named “recipes”. 
All custom recipes will reside here!
## Recipe Syntax
    {
  "type": "elementalamulets:elemental_combination",
  "elemental": {
    "item": "elementalamulets:air_amulet",
    "tier": 1
  },
  "ingredients": [
    {
      "item": "minecraft:slime_ball"
    },
    {
      "item": "minecraft:slime_ball"
    },
    {
      "item": "minecraft:rabbit_foot"
    },
    {
      "item": "minecraft:slime_ball"
    },
    {
      "item": "minecraft:slime_ball"
    },
    {
      "item": "minecraft:slime_ball"
    },
    {
      "item": "minecraft:rabbit_foot"
    },
    {
      "item": "minecraft:slime_ball"
    }
  ],
  "combination_time": 350,
  "tag_transfer": true,
  "result": {
    "item": "elementalamulets:jump_amulet",
    "nbt": "{\"elementalamulets:tier\":1}"
  }
}



