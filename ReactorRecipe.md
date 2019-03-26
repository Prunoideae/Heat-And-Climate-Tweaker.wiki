This is really similar to the FluidRecipe, but with no airflow requirement, and two fluid inputs and two fluid outputs.

get ReactorPrimer through mods.hac.Reactor.newRecipe() first.
supported methods for ReactorPrimer:

addInput(Object) - string or IItemstack

setOutput(IItemStack)

addHeat(int) Optional

setSecondary(IItemStack)

setChance(IItemStack)

setFluidI1(ILiquidStack)

setFluidI2(ILiquidStack)

setFluidO1(ILiquidStack)

setFluidO2(ILiquidStack)

setCatalyst(IItemStack[]) 

- this set the catalyst slot item, like Nickel Catalyst or anything you like. you can pass a number of catalyst to the method, then all of the items will be able to use as a catalyst in this recipe.

call ignite() when you're ready.