# About
This page describes the files in each folder, what you can name them, an what they do. For formatting within config files, see the wiki page for the specific generator.

# Config
All config files needed for the generators are located in the `config/` folder. See each heading below for more details.

## Outfit Config
The `config/outfit config/` folder contains config files needed for the outfit generator. You can have as many outfit config files in this folder as you like. To add more config files, copy an existing config file and name it something new. Make any changes and save it. Next time you run the generator, it will generate outfits based on your new config file in addition to the old one.

For example, if your folder contains:
```
outfits 1.txt
outfits 2.txt
advanced outfits.txt
```
The outfit generator will create outfits based on the properties of each file.

## Weapon Config
The `config/weapon config/` folder contains config files needed for weapon generation in the outfit generator. These config files work the same way as the ones in outfit config. 

## Ship Config
The `config/ship config/` folder contains config files needed for the ship generator. These config files work the same way as the ones in outfit config.

## Galaxy Config
The `config/galaxy config/` folder contains config files needed for the galaxy generator. These config files work the same way as the ones in outfit config.

## Description Config
The `config/description config/` folder contains both `descriptions` and `words` which are used for generating planet descriptions for galaxies.

The `config/description config/descriptions` folder contains the `description` files referenced in a `galaxy config`.

The `config/description config/words` folder contains the words used in a `description`.

# Names

# Output

# Additional Scripts