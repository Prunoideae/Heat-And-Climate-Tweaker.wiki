The FluidRecipe means those recipes produced by steel pot, pottery pot or tea pot.
This is something tricky and tedious, as there are too many things to specify.
First, we need to create a FluidPrimer, which represents the recipe you are creating:

fluidrecipe = mods.hac.FluidProcess.newRecipe();

then, add augments to add things you want to:

adding a input:
fluidrecipe.addInput(input);
this can only be a string of oredict entry's name, or an IItemStack
you can add multiple required items.

adding a heat requirement:
fluidrecipe.addHeatTier(heat);
heat tiers are integers from -5(ABSOLUTE) to 5(INFERNO).
you can add multiple required tier, if no heat tiers are specified, then the recipe will work in any heat condition.

adding a airflow requirement:
fluidrecipe.addAirflow(airflow):
airflow tiers are 0(TIGHT) 1(NORMAL) 2(FLOW) 3(WIND).
this works similar to heat.

adding a humidity requirement:
fluidrecipe.addHumidity(humid)
humidity tiers are 0(DRY) 1(NORMAL) 2(WET) 3(UNDERWATER).
this works similar to heat, too.

and other augments:
setOutput(IItemStack)
setSecondary(IItemStack) Optional
setChance(float) Optional
setFluidInput(ILiquidStack) Optional
setFluidOutput(ILiquidStack) Optional

once you set up all the things you want, call this to truly register the recipe:
fluidrecipe.ignite();
nothing will happen if you didn't call this.