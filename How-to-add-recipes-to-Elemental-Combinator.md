
## Preparations
1. You need any notepad that is capable of reading json files.
2. You need to understand JSON syntax.
3. You need to have this mod installed
## Creating and setting up a datapack
First of all, create a datapack. You can find how to create them [here](https://minecraft.fandom.com/wiki/Tutorials/Creating_a_data_pack),
then create another folder inside data folder, name it whatever you like(it’s your datapack’s id),
create folder named “recipes”. 
All custom recipes will reside here!
## Recipe Syntax
It’s pretty simple! Here is one example:

***

    {
      "type": "elementalamulets:elemental_combination",
      "elemental": {
        "item": "elementalamulets:air_amulet",
        "tier": 1
      },
      "ingredients": [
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

***

### Explanation of keys:
* type - a type of recipe, e.g: “minecraft:crafting” for crafting table
* elemental - an item in central slot of combinator, you can also put tier of item if it’s an amulet.
* ingredients - a list that consists of “ingredients”, you can also put tag as ingredient.
* combination_time - how long will combinator combine this recipe
* tag_transfer - will tags persist from elemental to result( used in upgrade recipes)
* result - is a result of our recipe, it has same syntax as ingredient but with key for nbt tags!

Mod’s recipe system is same as vanilla one, so if you don’t understand something, you can use this link:
[https://minecraft.fandom.com/wiki/Recipe](https://minecraft.fandom.com/wiki/Recipe)

Also here is a link for examples for Elemental Combination: [https://github.com/Frostygames0/Elemental-Amulets/tree/master/src/generated/resources/data/elementalamulets/recipes]
(https://github.com/Frostygames0/Elemental-Amulets/tree/master/src/generated/resources/data/elementalamulets/recipes)


