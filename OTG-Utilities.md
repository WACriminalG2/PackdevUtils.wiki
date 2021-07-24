The OTG Utilities snippet file provides intuitive Intellisense/auto-complete for Open Terrain Generator configuration in VScode.

![](https://github.com/WACriminalG2/PackdevUtils/blob/main/Images/Intellisense1.png)

This feature will allow you to insert common OTG functions quickly with just a few keystrokes, then easily fill in their parameters as quickly as you would fill in an online form.

After installing the snippet file in your VScode workspace, you may invoke OTG resources by beginning to type `@otg/`. This will provide a dropdown menu as seen above, that you can then scroll through or navigate using your up and down arrows. Once you find the resource you're looking for, simply press TAB or ENTER to insert it. In the following screenshot, I've inserted `@otg/Ore/`.

![](https://github.com/WACriminalG2/PackdevUtils/blob/main/Images/Intellisense2.png)

Note that after insertion, the individual parameters of the resource are highlighted separately from each other. When you insert a resource in this way, you may immediately begin typing to fill in the resource's first parameter (in this case, BlockName). Once you've filled in that parameter, press TAB to select the next parameter and begin typing. You may continue to do this throughout the entire resource, with each parameter being auto-selected for entry.

In addition, prior to selecting a resource, you may hover your mouse over its preview to see an explanation for each parameter.

Currently, the file provides support for the following resources:

# BIOME RESOURCES

* @otg/AboveWaterRes/
* @otg/Bamboo/
* @otg/Boulder/
* @otg/Cactus/
* @otg/CoralClaw/
* @otg/CoralMushroom/
* @otg/CoralTree/
* @otg/CustomObject/
* @otg/CustomStructure/
* @otg/Dungeon/
* @otg/Fossil/
* @otg/Grass/
* @otg/Iceberg/
* @otg/IceSpike/
* @otg/Kelp/
* @otg/Liquid/
* @otg/Ore/
* @otg/Plant/
* @otg/Reed/
* @otg/Registry/
* @otg/ReplaceBlocks/
* @otg/Sapling/
* @otg/SeaGrass/
* @otg/SeaPickle/
* @otg/SmallLake/
* @otg/SurfaceAndGroundControl/
* @otg/SurfacePatch/
* @otg/Tree/
* @otg/UnderGroundLake/
* @otg/UnderWaterOre/
* @otg/UnderWaterPlant/
* @otg/Vein/
* @otg/Vines/
* @otg/Well/

# WORLD RESOURCES

* @otg/BiomeGroup/

# BO3 RESOURCES

* @otg/BO3/Block/
* @otg/BO3/BlockCheck/
* @otg/BO3/BlockCheckNot/
* @otg/BO3/Branch/
* @otg/BO3/Entity/
* @otg/BO3/LightCheck/
* @otg/BO3/ModCheck/
* @otg/BO3/ModCheckNot/
* @otg/BO3/RandomBlock/
* @otg/BO3/WeightedBranch/