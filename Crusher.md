mods.hac.Crusher.addRecipe(input, output1, output2, output3, chance1, chance2, chance3, mold, fluidoutput);

You can pass null if you don't want to add something like a secondary output or fluid, but since now the augments are not optional.
As the Crow said, he didn't excepted a recipe which will consume multiple items every operation, so adding something like  <ore:blockGlass> * 32, will be dysfunctional.

mods.hac.Crusher.removeRecipe(IItemStack input, IItemStack mold);
remove a vanilla crusher recipe.