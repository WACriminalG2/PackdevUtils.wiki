The Masterful Machinery Utilities snippet file provides intuitive Intellisense/auto-complete for Masterful Machinery configuration in VScode.
![](https://github.com/WACriminalG2/PackdevUtils/blob/main/Images/MMIntellisense.png)

This feature will allow you to perform common MM tasks quickly with just a few keystrokes, then easily fill in their parameters as quickly as you would fill in an online form.

After installing the snippet file in your VScode workspace, you may invoke MM resources by beginning to type ``@mm/`` or ``@masterfulmachinery/``. This will provide a dropdown menu as seen above, that you can then scroll through or navigate using your up and down arrows. Once you find the resource you're looking for, simply press TAB or ENTER to insert it. In the following screenshot, I've inserted ``@mm/recipe/``.
![](https://github.com/WACriminalG2/PackdevUtils/blob/main/Images/MMIntellisense2.png)

Note that after insertion, the individual parameters of the recipe are highlighted separately from each other. When you insert a snippet in this way, you may immediately begin typing to fill in the first parameter (in this case, ``StructureName``). Once you've filled in that parameter, press TAB to select the next parameter and begin typing. You may continue to do this throughout the entire recipe, with each parameter being auto-selected for entry.

After filling in the parameters of a recipe, you can use further snippets to insert inputs and outputs, via ``@mm/input/`` and ``@mm/output/``.
![](https://github.com/WACriminalG2/PackdevUtils/blob/main/Images/MMIntellisense3.png)

Upon insertion, the input and output snippets also allow you to tab between their parameters quickly.
![](https://github.com/WACriminalG2/PackdevUtils/blob/main/Images/MMIntellisense4.png)

The MM Utilities snippets currently support the following insertions:
* `` @mm/structure/, or @mm/machine/``
* `` @mm/structure/legend/, or @mm/machine/legend/``
* `` @mm/process/, or @mm/recipe/``
* `` @mm/input/astral_starlight/``
* `` @mm/output/astral_starlight/``
* `` @mm/port/astral_starlight/``
* `` @mm/input/botania_mana/``
* `` @mm/output/botania_mana/``
* `` @mm/port/botania_mana/``
* `` @mm/input/create_rotation/``
* `` @mm/output/create_rotation/``
* `` @mm/port/create_rotation/``
* `` @mm/input/energy/``
* `` @mm/output/energy/``
* `` @mm/port/energy/``
* `` @mm/input/fluid/``
* `` @mm/output/fluid/``
* `` @mm/port/fluid/``
* `` @mm/input/item/``
* `` @mm/output/item/``
* `` @mm/port/item/``
* `` @mm/input/mekanism_gas/``
* `` @mm/output/mekanism_gas/``
* `` @mm/port/mekanism_gas/``
* `` @mm/input/mekanism_infuse/``
* `` @mm/output/mekanism_infuse/``
* `` @mm/port/mekanism_infuse/``
* `` @mm/input/mekanism_slurry/``
* `` @mm/output/mekanism_slurry/``
* `` @mm/port/mekanism_slurry/``
* `` @mm/input/pncr_pressure/``
* `` @mm/output/pncr_pressure/``
* `` @mm/port/pncr_pressure/``