## How to add custom recipes to **Elemental Combinator**

***

# Via **Datapacks**
You can add them using **datapacks**!
To create **datapack**, please refer to [https://minecraft.fandom.com/wiki/Data_Pack](https://minecraft.fandom.com/wiki/Data_Pack)!
Then you should add like you would add vanilla recipes.
Their syntax is pretty much straightforward:
`{
  "type": "elementalamulets:elemental_combination",
  "elemental": {
    "item": "elementalamulets:elemental_shards"
  },
  "ingredients": [
    {
      "tag": "elementalamulets:fire_element_convertible"
    },
    {
      "tag": "elementalamulets:fire_element_convertible"
    },
    {
      "tag": "elementalamulets:fire_element_convertible"
    },
    {
      "tag": "elementalamulets:fire_element_convertible"
    },
    {
      "tag": "elementalamulets:fire_element_convertible"
    },
    {
      "tag": "elementalamulets:fire_element_convertible"
    },
    {
      "tag": "elementalamulets:fire_element_convertible"
    },
    {
      "tag": "elementalamulets:fire_element_convertible"
    }
  ],
  "result": {
    "item": "elementalamulets:fire_element"
  }
}`
