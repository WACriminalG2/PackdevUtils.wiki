The Packdev Utils VScode extension provides JSON schema validation for various datapack files, including both vanilla and modded resources. Each schema is automatically assigned to files based on their folder path, so you can edit multiple types of resources within the same workspace and have their schema automatically detected. See below a list of currently supported schemas, along with their needed folder paths.

# AgriCraft
| Schema | Folder Path |
| ------ | ----------- |
| Fertilizer | ``*/agricraft/json/defaults/*_fertilizer.json`` |
| Mutation | ``*/agricraft/json/defaults/*_mutation.json`` |
| Plant | ``*/agricraft/json/defaults/*_plant.json`` |
| Soil | ``*/agricraft/json/defaults/*_soil.json`` |
| Weed | ``*/agricraft/json/defaults/*_weed.json`` |


# Architect's Palette
| Schema | Folder Path |
| ------ | ----------- |
| Warping | ``*/architects_palette/recipes/warping/*.json`` |

# Botany Pots
| Schema | Folder Path |
| ------ | ----------- |
| Crops | ``*/botanypots/recipes/crops/*.json`` |
| Fertilizers | ``*/botanypots/recipes/fertilizers/*.json`` |
| Soils | ``*/botanypots/recipes/soils/*.json`` |

# Bountiful
| Schema | Folder Path |
| ------ | ----------- |
| Decrees | ``*/bounties/decrees/*.json`` |
| Pools | ``*/bounties/pools/*.json`` |

# Cave Generator
| Schema | Folder Path |
| ------ | ----------- |
| Preset | ``*/config/cavegenerator/presets/*.json or .jsonc`` |

As VScode is unable to apply regular JSON schema validation to HJSON and CAVE files, you'll want to temporarily use a .json or .jsonc extension for your presets while editing them. Do note that schema validation is unable to include some of CG's more advanced features such as variables, functions, and imports. For best results with CG, use its native file format and syntax. This schema validation is intended as a learning tool for new CG preset developers and an in-editor reference tool. There are other extensions available on VScode that will allow you to freely convert files between json and hjson syntax.

# Compact Crafting
| Schema | Folder Path |
| ------ | ----------- |
| Miniaturization | ``*/compactcrafting/recipes/miniaturization/*.json`` |

# Crock Pot
| Schema | Folder Path |
| ------ | ----------- |
| Cooking | ``*/data/*/crock_pot/*.json`` |

# Custom Machinery
| Schema | Folder Path |
| ------ | ----------- |
| Machine | ``*/data/*/machines/*.json`` |
| Recipe | ``*/recipes/custommachinery/*.json`` |
| Upgrade | ``*/data/*/upgrades/*_upgrade.json`` |

# Ex Nihilo Sequentia
| Schema | Folder Path |
| ------ | ----------- |
| Compost | ``*/exnihilosequentia/recipes/compost/*.json`` |
| Crook | ``*/exnihilosequentia/recipes/crook/*.json`` |
| Crucible | ``*/exnihilosequentia/recipes/crucible/*.json`` |
| Fluid-Item Transformation | ``*/exnihilosequentia/recipes/fluid_item/*.json`` |
| Fluid-On-Top Transformation | ``*/exnihilosequentia/recipes/fluid_on_top/*.json`` |
| Fluid Transformation | ``*/exnihilosequentia/recipes/fluid_transform/*.json`` |
| Hammer | ``*/exnihilosequentia/recipes/hammer/*.json`` |
| Heat | ``*/exnihilosequentia/recipes/heat/*.json`` |
| Sieve | ``*/exnihilosequentia/recipes/sieve/*.json`` |

# Extended Crafting
| Schema | Folder Path |
| ------ | ----------- |
| Combination Crafting | ``*/recipes/extendedcrafting/combination/*.json`` |
| Compression Crafting | ``*/recipes/extendedcrafting/compression/*.json`` |
| Ender Crafting | ``*/recipes/extendedcrafting/ender_crafting/*.json`` |
| Singularity | ``*/config/extendedcrafting/singularities/*.json`` |

# Farmer's Delight
| Schema | Folder Path |
| ------ | ----------- |
| Cooking Pot Recipe | ``*/recipes/farmersdelight/cooking/*.json`` |
| Cutting Board Recipe | ``*/recipes/farmersdelight/cutting/*.json`` |

# Farming for Blockheads
| Schema | Folder Path |
| ------ | ----------- |
| Market Registry | ``*/data/*/farmingforblockheads_compat/*.json`` or ``*/config/farmingforblockheads/MarketRegistry.json`` |

# Immersive Engineering
| Schema | Folder Path |
| ------ | ----------- |
| Cloche | ``*/recipes/immersiveengineering/cloche/*.json`` |

# Immersive Portals
| Schema | Folder Path |
| ------ | ----------- |
| Portals | ``*/data/*/custom_portal_generation/*.json`` |

# InControl
| Schema | Folder Path |
| ------ | ----------- |
| Spawn.json | ``*/config/incontrol/spawn.json`` |
| Spawner.json | ``*/config/incontrol/spawner.json`` |
| SummonAid.json | ``*/config/incontrol/summonaid.json`` |

# Iron Jetpacks
| Schema | Folder Path |
| ------ | ----------- |
| Jetpack | ``*/config/ironjetpacks/jetpacks/*.json`` |

# Lycanite's Mobs
| Schema | Folder Path |
| ------ | ----------- |
| Creatures | ``*/config/lycanitesmobs/creatures/*.json`` |
| Elements | ``*/config/lycanitesmobs/elements/*.json`` |
| Spawners | ``*/config/lycanitesmobs/spawners/*.json`` |

# Masterful Machinery
| Schema | Folder Path |
| ------ | ----------- |
| Controller | ``*/masterful_machinery/controllers/*.json`` |
| Process | ``*/mm/recipes/*.json`` |
| Structure | ``*/mm/recipes/structures/*.json`` |

# Minecraft
| Schema | Folder Path |
| ------ | ----------- |
| Loot Tables | ``*/loot_tables/*.json`` |
| Tags | ``*/tags/*.json`` |

# Mystic Alchemy
| Schema | Folder Path |
| ------ | ----------- |
| Potion Ingredient | ``*/mysticalchemy/recipes/ingredients/*.json`` |

# Mystical Agriculture
| Schema | Folder Path |
| ------ | ----------- |
| Infusion Recipe | ``*/recipes/mysticalagriculture/infusion/*.json`` |
| Reprocessing Recipe | ``*/recipes/mysticalagriculture/reprocessing/*.json`` |
| Soul Extraction Recipe | ``*/recipes/mysticalagriculture/soul_extraction/*.json`` |

# Mystical Customization
| Schema | Folder Path |
| ------ | ----------- |
| Crop | ``*/config/mysticalcustomization/crops/*.json`` |
| Crop Tier | ``*/config/mysticalcustomization/tiers/*.json`` |
| Crop Type | ``*/config/mysticalcustomization/types/*.json`` |
| Mob Soul Type | ``*/config/mysticalcustomization/mobsoultypes/*.json`` |

# Origins
| Schema | Folder Path |
| ------ | ----------- |
| Layers | ``*/data/*/origin_layers/*.json`` |
| Origins | ``*/data/*/origins/*.json`` |
| Powers | ``*/data/*/powers/*.json`` |

# Patchouli
| Schema | Folder Path |
| ------ | ----------- |
| Book | ``*/patchouli_books/*/book.json`` |
| Category | ``*/patchouli_books/*/categories/*.json`` |
| Entry | ``*/patchouli_books/*/entries/*.json`` |

# Project Rankine
| Schema | Folder Path |
| ------ | ----------- |
| Evaporation | ``*/data/rankine/recipes/evaporation/*.json`` |

# Resourceful Bees
| Schema | Folder Path |
| ------ | ----------- |
| Bees | ``*/resourcefulbees/bees/*.json`` |
| Honey | ``*/resourcefulbees/honey/*.json`` |
| Traits | ``*/resourcefulbees/traits/*.json`` |

# Scavenge
| Schema | Folder Path |
| ------ | ----------- |
| Script | ``*/scavenge_scripts/*.json`` |

# Silent's Gems 3
| Schema | Folder Path |
| ------ | ----------- |
| Token Enchanting | ``*/silentgems/recipes/token_enchanting/*.json`` |

# Solar Cooker
| Schema | Folder Path |
| ------ | ----------- |
| Solar Cooking | ``*/data/*solarcooker/recipes/*.json`` |

# Spoiled
| Schema | Folder Path |
| ------ | ----------- |
| Food Spoiling | ``*/data/spoiled/recipes/spoiling/*.json`` |

# Tetra
| Schema | Folder Path |
| ------ | ----------- |
| Materials | ``*/tetra/materials/*.json`` |

# Tips
| Schema | Folder Path |
| ------ | ----------- |
| Tooltip | ``*/assets/*/tips/*.json`` |