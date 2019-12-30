# About
This page describes the files in each folder, what you can name them, and what they do. For more information on config file format, see the wiki page for each generator.

# Config
All config files needed for the generators are located in sub-folders of the `config/` folder. See each heading below for more details.

## Outfit Config
The `config/outfit config/` folder contains config files needed for the outfit generator. You can have as many outfit config files in this folder as you like. To add more config files, copy an existing config file and name it something new. Make any changes and save it. Next time you run the generator, it will generate outfits based on your new config file in addition to the old one.

For example, if your folder contains:
```
outfits 1.txt
outfits 2.txt
advanced outfits.txt
```
The outfit generator will create outfits based on each file.

## Weapon Config
The `config/weapon config/` folder contains config files needed for weapon generation in the outfit generator. These config files work the same way as the ones in outfit config. 

## Ship Config
The `config/ship config/` folder contains config files needed for the ship generator. These config files work the same way as the ones in outfit config.

## Galaxy Config
The `config/galaxy config/` folder contains config files needed for the galaxy generator. These config files work the same way as the ones in outfit config.

## Description Config
The `config/description config/` folder contains both `description` and `word` files which are used for generating planet descriptions for the galaxy generator.

- The `config/description config/descriptions` folder contains the `description` files referenced in a `galaxy config`.
- The `config/description config/words` folder contains the `words` used in a `description`.

## Planet Config

The `config/planet config/` folder contains miscellaneous and planet-related configs for galaxy generation.
### Commodities
`config/planet config/commodities` contains the min and max values for each `commodity`. See the commodities section of the galaxy generator page for more information.
### Fleets
`config/planet config/fleets` contains fleet configs that are referenced in a `galaxy config`.
### Landscape Images
`config/planet config/landscape images` contains lists of landscape images that can be referenced in a `word's` `properties` file.
### Planet Sprites
`config/planet config/planet sprites` contains `planet sprite lists` that can be referenced in a `word's` `properties` file or a `planet sprites config` file. This folder also contains the special `000 stars.txt` which has properties related to generating stars.
### Planet Sprites Config
`config/planet config/planet sprites config` contains configs for which `planet sprite list` to use in which area of a system. You can control which planets spawn close to the star, in the habitable zone, outside it, etc. The `planet sprite config` file is referenced in a `galaxy config`.

# Names
The `names/` folder contains `name lists` which can be referenced by `galaxy configs` for star names or planet names. 

# Output
Every generator outputs its files to the `output/` folder, usually with a helpful prefix to differentiate files. For example, ships generated from a config named `advanced.txt` will have the prefix `ships ` added, so the final result will be `ships advanced.txt`. 

# Additional Scripts
The `additional scripts/` folder contains additional small scripts. Currently, it only includes a script to convert hyperlanes to wormholes in a created galaxy. See the README included in its folder for instructions on use.