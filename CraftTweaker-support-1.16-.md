# ElementalCombination



This class was added by a mod with mod-id `elementalamulets`. So you need to have this mod installed if you want to use this feature.

## Importing the class

It might be required for you to import the package if you encounter any issues (like casting an Array), so better be safe than sorry and add the import at the very top of the file.
```zenscript
import mods.elementalamulets.ElementalCombination;
```


## Implemented Interfaces
ElementalCombination implements the following interfaces. That means all methods defined in these interfaces are also available in ElementalCombination

- [IRecipeManager](/vanilla/api/managers/IRecipeManager)

## Methods

:::group{name=addJSONRecipe}

Return Type: void

```zenscript
ElementalCombination.addJSONRecipe(name as string, data as IData) as void
```

| Parameter | Type | Description |
|-----------|------|-------------|
| name | string | No Description Provided |
| data | [IData](/vanilla/api/data/IData) | No Description Provided |


:::

:::group{name=addRecipe}

Adds Elemental Combination recipe!

Return Type: void

```zenscript
// ElementalCombination.addRecipe(name as string, cooldown as int, tagTransfer as boolean, output as IItemStack, elemental as IItemStack, ingredients as IIngredient[]) as void

myElementalCombination.addRecipe("elemental_combination_test", 40, false, <item:minecraft:dirt>, <item:elementalamulets:elemental_shards>, <item:minecraft:gold_ingot>, <item:minecraft:gold_ingot>);
```

| Parameter | Type | Description |
|-----------|------|-------------|
| name | string | name of recipe |
| cooldown | int | how long will combinator charge |
| tagTransfer | boolean | transfer all nbt data to output |
| output | [IItemStack](/vanilla/api/items/IItemStack) | what will be crafted |
| elemental | [IItemStack](/vanilla/api/items/IItemStack) | central slot |
| ingredients | [IIngredient](/vanilla/api/items/IIngredient)[] | slots around elemental slot |


:::

:::group{name=getAllRecipes}

Return Type: stdlib.List&lt;[WrapperRecipe](/vanilla/api/recipe/WrapperRecipe)&gt;

```zenscript
// ElementalCombination.getAllRecipes() as stdlib.List<WrapperRecipe>

myElementalCombination.getAllRecipes();
```

:::

:::group{name=getRecipeByName}

Return Type: [WrapperRecipe](/vanilla/api/recipe/WrapperRecipe)

```zenscript
ElementalCombination.getRecipeByName(name as string) as WrapperRecipe
```

| Parameter | Type | Description |
|-----------|------|-------------|
| name | string | No Description Provided |


:::

:::group{name=getRecipeMap}

Return Type: [WrapperRecipe](/vanilla/api/recipe/WrapperRecipe)[[MCResourceLocation](/vanilla/api/util/MCResourceLocation)]

```zenscript
// ElementalCombination.getRecipeMap() as WrapperRecipe[MCResourceLocation]

myElementalCombination.getRecipeMap();
```

:::

:::group{name=getRecipesByOutput}

Return Type: stdlib.List&lt;[WrapperRecipe](/vanilla/api/recipe/WrapperRecipe)&gt;

```zenscript
ElementalCombination.getRecipesByOutput(output as IIngredient) as stdlib.List<WrapperRecipe>
```

| Parameter | Type | Description |
|-----------|------|-------------|
| output | [IIngredient](/vanilla/api/items/IIngredient) | No Description Provided |


:::

:::group{name=removeAll}

Return Type: void

```zenscript
// ElementalCombination.removeAll() as void

myElementalCombination.removeAll();
```

:::

:::group{name=removeByModid}

Return Type: void

```zenscript
ElementalCombination.removeByModid(modid as string) as void
```

| Parameter | Type | Description |
|-----------|------|-------------|
| modid | string | No Description Provided |


:::

:::group{name=removeByModid}

Return Type: void

```zenscript
ElementalCombination.removeByModid(modid as string, exclude as RecipeFilter) as void
```

| Parameter | Type | Description |
|-----------|------|-------------|
| modid | string | No Description Provided |
| exclude | [RecipeFilter](/vanilla/api/recipe/RecipeFilter) | No Description Provided |


:::

:::group{name=removeByName}

Return Type: void

```zenscript
ElementalCombination.removeByName(name as string) as void
```

| Parameter | Type | Description |
|-----------|------|-------------|
| name | string | No Description Provided |


:::

:::group{name=removeByRegex}

Return Type: void

```zenscript
ElementalCombination.removeByRegex(regex as string) as void
```

| Parameter | Type | Description |
|-----------|------|-------------|
| regex | string | No Description Provided |


:::

:::group{name=removeRecipe}

Return Type: void

```zenscript
ElementalCombination.removeRecipe(output as IIngredient) as void
```

| Parameter | Type | Description |
|-----------|------|-------------|
| output | [IIngredient](/vanilla/api/items/IIngredient) | No Description Provided |


:::

:::group{name=removeRecipe}

Return Type: void

```zenscript
ElementalCombination.removeRecipe(output as IItemStack) as void
```

| Parameter | Type | Description |
|-----------|------|-------------|
| output | [IItemStack](/vanilla/api/items/IItemStack) | No Description Provided |


:::

:::group{name=removeRecipeByInput}

Return Type: void

```zenscript
ElementalCombination.removeRecipeByInput(input as IItemStack) as void
```

| Parameter | Type | Description |
|-----------|------|-------------|
| input | [IItemStack](/vanilla/api/items/IItemStack) | No Description Provided |


:::

:::group{name=replaceRecipe}

Replaces Elemental Combination recipe with provided name with your recipe
 If recipe is not Elemental Combination it will not replaced but added

Return Type: void

```zenscript
// ElementalCombination.replaceRecipe(name as string, cooldown as int, tagTransfer as boolean, output as IItemStack, elemental as IItemStack, ingredients as IIngredient[]) as void

myElementalCombination.replaceRecipe("modid:recipe_to_replace", 40, false, <item:minecraft:dirt>, <item:elementalamulets:elemental_shards>, <item:minecraft:gold_ingot>, <item:minecraft:gold_ingot>);
```

| Parameter | Type | Description |
|-----------|------|-------------|
| name | string | No Description Provided |
| cooldown | int | No Description Provided |
| tagTransfer | boolean | No Description Provided |
| output | [IItemStack](/vanilla/api/items/IItemStack) | No Description Provided |
| elemental | [IItemStack](/vanilla/api/items/IItemStack) | No Description Provided |
| ingredients | [IIngredient](/vanilla/api/items/IIngredient)[] | No Description Provided |


:::


## Properties

| Name | Type | Has Getter | Has Setter | Description |
|------|------|------------|------------|-------------|
| allRecipes | stdlib.List&lt;[WrapperRecipe](/vanilla/api/recipe/WrapperRecipe)&gt; | true | false | No Description Provided |
| recipeMap | [WrapperRecipe](/vanilla/api/recipe/WrapperRecipe)[[MCResourceLocation](/vanilla/api/util/MCResourceLocation)] | true | false | No Description Provided |

