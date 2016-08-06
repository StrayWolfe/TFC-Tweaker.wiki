* [[Fluid Conversion | Barrel#fluid-conversion]]
* [[Item Conversion | Barrel#item-conversion]]
* [[Aged Fluid | Barrel#aged-fluid]]
* [[Fluid Combination | Barrel#fluid-combination]]

***


#Fluid Conversion
##Add Fluid Conversion Recipe

Output Stack (Optional), Output Fluid(in mb), Input Stack, Input Fluid(in mb), Min Tech Level (Default: 1, Optional), Sealed (Default: true, Optional), Sealed Time (Default: 8, Optional), Removes Liquid (Default: true, Optional), Allow Any Stack (Default: true, Optional)

    mods.Terrafirmacraft.Barrel.addItemFluidConversion(<minecraft:wool>, <liquid:freshwater> * 1000, <minecraft:wool:1>, <liquid:limewater> * 1000, 0,  true, 1, true, true);
    mods.Terrafirmacraft.Barrel.addItemFluidConversion(<minecraft:wool>, <liquid:freshwater> * 1000, <minecraft:wool:1>, <liquid:limewater> * 1000, 0,  true, 1, true);
    mods.Terrafirmacraft.Barrel.addItemFluidConversion(<minecraft:wool>, <liquid:freshwater> * 1000, <minecraft:wool:1>, <liquid:limewater> * 1000, 0,  true, 1);
    mods.Terrafirmacraft.Barrel.addItemFluidConversion(<minecraft:wool>, <liquid:freshwater> * 1000, <minecraft:wool:1>, <liquid:limewater> * 1000, 0);
    mods.Terrafirmacraft.Barrel.addItemFluidConversion(<minecraft:wool>, <liquid:freshwater> * 1000, <minecraft:wool:1>, <liquid:limewater> * 1000);

    mods.Terrafirmacraft.Barrel.addItemFluidConversion(<liquid:tannin> * 1000, <minecraft:log>, <liquid:freshwater> * 1000, 0, false, 0, true, false);
    mods.Terrafirmacraft.Barrel.addItemFluidConversion(<liquid:tannin> * 1000, <minecraft:log>, <liquid:freshwater> * 1000, 0, false, 0, true);
    mods.Terrafirmacraft.Barrel.addItemFluidConversion(<liquid:tannin> * 1000, <minecraft:log>, <liquid:freshwater> * 1000, 0, false, 0);
    mods.Terrafirmacraft.Barrel.addItemFluidConversion(<liquid:tannin> * 1000, <minecraft:log>, <liquid:freshwater> * 1000, 0);
    mods.Terrafirmacraft.Barrel.addItemFluidConversion(<liquid:tannin> * 1000, <minecraft:log>, <liquid:freshwater> * 1000);

##Remove Fluid Conversion Recipe

Input Stack, Input Fluid(in mb)

    mods.Terrafirmacraft.Barrel.removeItemFluidConversion(<terrafirmacraft:item.Log>, <liquid:freshwater> * 1000);

***


#Item Conversion
##Add Item Conversion Recipe

Output Stack, Input Stack, Input Fluid(in mb), Min Tech Level (Default: 1, Optional), Sealed (Default: true, Optional), Sealed Time (Default: 8, Optional), Allow Any Stack (Default: true, Optional)

    mods.Terrafirmacraft.Barrel.addItemConversion(<terrafirmacraft:item.Mortar>, <minecraft:sand>, <liquid:limewater> * 100, 0, true, 8, true);
    mods.Terrafirmacraft.Barrel.addItemConversion(<terrafirmacraft:item.Mortar>, <minecraft:sand>, <liquid:limewater> * 100, 0, true, 8);
    mods.Terrafirmacraft.Barrel.addItemConversion(<terrafirmacraft:item.Mortar>, <minecraft:sand>, <liquid:limewater> * 100, 0);
    mods.Terrafirmacraft.Barrel.addItemConversion(<terrafirmacraft:item.Mortar>, <minecraft:sand>, <liquid:limewater> * 100);

##Remove Item Conversion Recipe

Input Stack, Input Fluid(in mb)

    mods.Terrafirmacraft.Barrel.removeItemConversion(<terrafirmacraft:Sand:*> * 16, <liquid:limewater> * 100);

***


#Aged Fluid
##Add Aged Fluid Recipe

Output Fluid(in mb), Input Fluid(in mb), Min Tech Level (Default: 1, Optional), Sealed (Default: true, Optional), Sealed Time (Default: 1, Optional)

    mods.Terrafirmacraft.Barrel.ageFluid(<liquid:milkcurdled> * 1000, <liquid:milk> * 1000, 0, true, 1);
    mods.Terrafirmacraft.Barrel.ageFluid(<liquid:milkcurdled> * 1000, <liquid:milk> * 1000, 0);
    mods.Terrafirmacraft.Barrel.ageFluid(<liquid:milkcurdled> * 1000, <liquid:milk> * 1000);

***


#Fluid Combination
##Add Fluid Combination Recipe

Output Fluid(in mb), Barrel Fluid(in mb), Input Fluid(in mb)

    mods.Terrafirmacraft.Barrel.addFluidCombination(<liquid:vinegar> * 10000, <liquid:saltwater> * 9000, <liquid:milk> * 1000);

##Remove Fluid Combination Recipe

Output Fluid(in mb), Barrel Fluid(in mb), Input Fluid(in mb)

    mods.Terrafirmacraft.Barrel.removeFluidCombination(<liquid:milkvinegar> * 10000, <liquid:milk> * 9000, <liquid:vinegar> * 1000);