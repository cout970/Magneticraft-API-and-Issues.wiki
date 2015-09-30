Following Magneticraft machines support MineTweaker:
* [Crusher](#user-content-crusher)
* [Grinder](#user-content-grinder)
* [Sifter](#user-content-sifter)
* [Thermopile](#user-content-thermopile)
* [Biomass Burner](#user-content-biomass-burner)
* [Oil Distillery](#user-content-oil-distillery)
* [Refinery](#user-content-refinery)
* [Polymerizer](#user-content-polymerizer)
* [Crushing Table](#user-content-crushing-table)

#Crusher#
Class: mods.magneticraft.Crusher

Methods:
* [addRecipe](#user-content-addrecipe)
* [removeRecipe](#user-content-removerecipe)

##addRecipe##
Arguments:
* ItemStack in - input stack
* ItemStack out0 - guaranteed main output
* ItemStack out1 - secondary output
* float prob1 - probability of secondary output (0-1 where 0 = no output, 1 = guaranteed output)
* ItemStack out2 - tertiary output
* float prob2 - probability of tertiary output (0-1 where 0 = no output, 1 = guaranteed output)

Usage example:

    mods.magneticraft.Crusher.addRecipe(<minecraft:dirt>, <minecraft:diamond> * 2, <minecraft:emerald>, 0.5, <minecraft:dirt>, 0.1);
    //takes 1 dirt, gives 2 diamonds with 50% chance to also give an emerald and 10% chance to give dirt back
##removeRecipe##
Arguments:
* ItemStack in - input stack for removal

Usage example:

    mods.magneticraft.Crusher.removeRecipe(<minecraft:dirt>);
    //removes all recipes that have dirt as their input
#Grinder#
Methods:
Class: mods.magneticraft.Grinder

Methods:
* [addRecipe](#user-content-addrecipe-1)
* [removeRecipe](#user-content-removerecipe-1)

##addRecipe##
Arguments:
* ItemStack in - input stack
* ItemStack out0 - guaranteed main output
* ItemStack out1 - secondary output
* float prob1 - probability of secondary output (0-1 where 0 = no output, 1 = guaranteed output)
* ItemStack out2 - tertiary output
* float prob2 - probability of tertiary output (0-1 where 0 = no output, 1 = guaranteed output)

Usage example:

    mods.magneticraft.Grinder.addRecipe(<minecraft:dirt>, <minecraft:diamond> * 2, <minecraft:emerald>, 0.5, <minecraft:dirt>, 0.1);
    //takes 1 dirt, gives 2 diamonds with 50% chance to also give an emerald and 10% chance to give dirt back
##removeRecipe##
Arguments:
* ItemStack in - input stack for removal

Usage example:

    mods.magneticraft.Grinder.removeRecipe(<minecraft:dirt>);
    //removes all recipes that have dirt as their input
#Sifter#
Class: mods.magneticraft.Sifter

Methods:
* [addRecipe](#user-content-addrecipe-2)
* [removeRecipe](#user-content-removerecipe-2)

##addRecipe##
Arguments:
* ItemStack in - input stack
* ItemStack out0 - guaranteed main output
* ItemStack out1 - secondary output
* float prob1 - probability of secondary output (0-1 where 0 = no output, 1 = guaranteed output)

Usage example:

    mods.magneticraft.Sifter.addRecipe(<minecraft:dirt>, <minecraft:diamond> * 2, <minecraft:emerald>, 0.5);
    //takes 1 dirt, gives 2 diamonds with 50% chance to also give an emerald
##removeRecipe##
Arguments:
* ItemStack in - input stack for removal

Usage example:

    mods.magneticraft.Sifter.removeRecipe(<minecraft:dirt>);
    //removes all recipes that have dirt as their input
#Thermopile#
Methods:
* [addHotSource](#user-content-addhotsource)
* [addColdSource](#user-content-addcoldsource)
* [removeHeatSource](#user-content-removeheatsource)

##addHotSource##

##addColdSource##

##removeHeatSource##

#Biomass Burner#
Methods:
* [addFuel](#user-content-addfuel)
* [removeFuel](#user-content-removefuel)

##addFuel##

##removeFuel##

#Oil Distillery#
Methods:
* [addRecipe](#user-content-addrecipe-3)
* [removeRecipe](#user-content-removerecipe-3)

##addRecipe##

##removeRecipe##

#Refinery#
Methods:
* [addRecipe](#user-content-addrecipe-4)
* [removeRecipe](#user-content-removerecipe-4)

##addRecipe##

##removeRecipe##

#Polymerizer#
Methods:
* [addRecipe](#user-content-addrecipe-5)
* [removeRecipe](#user-content-removerecipe-5)

##addRecipe##

##removeRecipe##
#Crushing Table#
Class: mods.magneticraft.CrushingTable

Methods:
* [addRecipe](#user-content-addrecipe-6)
* [removeRecipe](#user-content-removerecipe-6)

##addRecipe##
Arguments:
* ItemStack in - input stack
* ItemStack out0 - output

Usage example:

    mods.magneticraft.CrushingTable.addRecipe(<minecraft:dirt>, <minecraft:diamond> * 2);
    //takes 1 dirt, gives 2 diamonds
##removeRecipe##
Arguments:
* ItemStack in - input stack for removal

Usage example:

    mods.magneticraft.CrushingTable.removeRecipe(<minecraft:dirt>);
    //removes all recipes that have dirt as their input