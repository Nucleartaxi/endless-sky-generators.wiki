# About
The galaxy generator allows you to generate fully featured galaxies. This page will cover the many configurable options available to you to create the perfect galaxy the way you want it.

# Galaxy Configs
Galaxy configs are placed in the `config/galaxy config/` folder. One galaxy is generated per config file and you can have as many config files as you want. To create a new config file, simply copy an existing config file and change the desired values.

Configs look something like this:
```
name_of_property
value
```
In other words, the first line is the name of the property, and the next line is a value: usually a string or a number (depending on the property). For example:
```
galaxy_seed
123
```
The galaxy seed for this galaxy config would be `123`.

Additional text after the property name (ex. galaxy_seed) is ignored, so sometimes there are helpful comments. This config would function identically to the example above:
```
galaxy_seed - changes which seed this galaxy config uses for generation
123
```

### Types of Inputs
This list shows the types of inputs a property may accept.
- `int` means it accepts an integer (a whole number), for example `12` or `257`. Some numbers are rounded in the generator before they are outputted. If this happens, it will be specified in the comment. 
- `dec` means it accepts a decimal number, for example `.2` or `1.5`. If the input only accepts values in a specific range, this will be specified in the comment. 
- `string` means it accepts a string (text). If the input accepts a string, the comment will tell you if it requires specific strings as inputs. For example, `system_level_generation_type` only accepts the strings `random` and `radial`.
- `bool` means it accepts a boolean value (`true` or `false`).

# Properties in Galaxy Configs
This section will describe all of the properties in a galaxy config, how they work, and how to use them. 

## System Placement
These settings within a galaxy config change how systems are placed.
- `galaxy_seed` - `int` Changes which seed this galaxy config uses for generation. Changing the seed will generate a different galaxy.
- `galaxy_systems` - `int` or `auto` The initial number of systems randomly generated in the galaxy. After this number of systems are generated, systems that are closer together than `system_delete_distance` are deleted. This means that your total number of systems will be less than this number. You can also type `auto` to automatically choose the number of systems based on your galaxy's area.
- `system_delete_distance` - `int` Delete any systems this close together. Using lower values will make the galaxy denser, and using higher values will make the galaxy less dense. If this number is too high, jump drive travel may be impossible. Values around `50` usually give you a good vanilla-like distribution.
- `galaxy_is_circle` - `bool` Should the galaxy be generated in a circle or a square. `true` generates the galaxy in a circle, and `false` generates the galaxy in a square.
- `galaxy_center_x` - `int` x-coordinate of the center of the galaxy
- `galaxy_center_y` - `int` y-coordinate of the center of the galaxy
- `galaxy_radius_x` - `int` Radius of the galaxy from the center in the x-direction. The total length (diameter) of the galaxy will be twice this amount.
- `galaxy_radius_y` - `int` Radius of the galaxy from the center in the y-direction. The total length (diameter) of the galaxy will be twice this amount.
- `hyperlane_min_distance` - `int` Minimum distance between 2 systems for a hyperlane to generate. It is recommended to have this equal to the `system_delete_distance`.
- `hyperlane_max_distance` - `int` Maximum distance between systems a hyperlane will generate. Values around `100` usually give you a good vanilla-like distribution.

## System Levels
System levels are a way to assign a broad range of properties from a single number. System levels range from 1 (lowest) to 5 (highest). Each system is assigned a system level, and then assigned other properties (such as commodities) based on its system level. 

### System Level Generation Types
There are 2 ways system levels can be assigned to systems: `random` and `radial`. `radial` is recommended because it allows smooth transitions between developed and less developed areas of the galaxy.
- `random` randomly assigns each system a system level. This means you could end up with a level 1 system right next to a level 5 system. 
- `radial` assigns system levels to systems based on proximity to generated level 5 points on the map. This means system levels will be assigned in a smooth gradient. Level 5 systems would be closest to a level 5 point, while level 1 systems would be farthest away.

### System Level Properties
All properties related to system levels.
- `system_level_generation_type` - `string`: `random` or `radial` Decides how system levels are assigned to systems. Only accepts strings `random` or `radial`.
- `system_level_debug` - `bool` Adds a system's level to its system name so you can see its level in the galaxy map. For example, if the `Sol` system is level 5, it would look like `Sol [5]` with this set to `true`. This is very useful to see which what level a system is. Once you are happy with how the system levels are distributed, you should set this to `false` and regenerate your galaxy so you have the names without the numbers in (ex. so you have `Sol` instead of `Sol [5]` at the end).

###
- `num_points_level_5` - `int` number of level 5 points to be used by the `radial` system level generation type. If this is 0, all systems are assigned a system level of 1. Only used if system level generation type is `radial`.
- `min_radius_from_center_level_5` - `int` minimum radius from the center of the galaxy that a level 5 point can generate. Only used if system level generation type is `radial`.
- `max_radius_from_center_level_5` - `int` maximum radius from the center of the galaxy that a level 5 point can generate. Only used if system level generation type is `radial`.
- `effect_radius_level_5` - `int` radius of effect of level 5 points (basically area of effect of the gradient from a level 5 point). Systems closest to the center will have the highest level while systems farthest will have the lowest. Systems completely outside this radius will automatically have the lowest level (1). Only used if system level generation type is `radial`.
###
- `level_x_description` - `string` name of text file in `config/description config/descriptions/` to use for planet descriptions in level x systems. `x` refers to a system level (5 in total)
- `level_x_spaceport` - `string` name of text file in `config/description config/descriptions/` to use for spaceport descriptions in level x systems. `x` refers to a system level (5 in total)
- `level_x_fleets` - `string`: `fleets file, min, max` Fleets to use for level x systems. `x` refers to a system level (5 in total)
  - `fleets file` is the name of a text file in `config/planet config/fleets/`.
  - `min` is the minimum number of fleets to select from this file.
  - `max` is the maximum number of fleets to select from this file.

Fleets example:
```
level_3_fleets
medium fleets, 2, 4
```
This means that level 3 systems will get a random number of fleets between 2 and 4 from the `medium fleets` file.


## Misc Properties
Contains other misc properties such as which names to use and the galaxy's government.
- `system_namelist_file` - `string` Name of text file in the `names/` folder to use for star names for this galaxy.
- `planet_name_list` - `string` Name of text file in the `names/` folder to use for planet names for this galaxy.
- `galaxy_government` - `string` Name of government to use for systems in this galaxy
- `planet_sprites_config_file` - name of config file in `config/planet config/planet sprites config/`. This config controls which planet sprites to use where in a system in relation to its habitable zone. See its page for more details.


# Descriptions
The galaxy generator has a highly customizable planet description generator. When properly used, you could theoretically create hundreds or thousands of unique planet and spaceport descriptions for your planets. There are 2 main components to the planet description generator: `descriptions` and `words`.
## Descriptions
A description is a text file located in `config/description config/descriptions/`. The description file can be named anything you like, but try to name it something descriptive so you know what it is for. 

You can also have different planet descriptions for different system levels. To do this, enter the name of the desired description file for `level_x_description` in your galaxy config (x being the system level).

When the generator chooses a description file based on system level, it selects a random line from the description file to use as the description.

For example:
```
The hot desert that spans most of the planet has rolling sand dunes.
This frozen world has a thin atmosphere and a low population.
Vast oceans cover the surface of this planet.
```
When this description file is used, one of these 3 lines will be selected at random to use as the planet's description. The next section will cover how to get more variety out of these 3 simple descriptions.

## Words
A `word` is some text enclosed by `<` `>` in a description or word that gets replaced with some other text at random from its word file. `word` files are located in `config/description config/words/`. The best way to understand how they work is to go through some examples.

### Example 1 - Single word
We will continue with the description example used above, but focus on the first description.
```
The hot desert that spans most of the planet has rolling sand dunes.
```
Say we want to add more variance and descriptiveness to the temperature in this description. We will change `hot` to `<hot>` and then add a text file named `hot.txt` to `config/description config/words/`. 

Our description now looks like this:
```
The <hot> desert that spans most of the planet has rolling sand dunes.
```

In our new file (`config/description config/words/hot.txt`), let's add some more descriptive synonyms.

Our word file `hot.txt` looks like this:
```
warm
hot
scorched
boiling
searing
```
Whenever the generator sees the word `<hot>` in a description or word, it will replace it with a random line from `hot.txt`.

Now we have 5 different possibilities for the first description:
```
The warm desert that spans most of the planet has rolling sand dunes.
The hot desert that spans most of the planet has rolling sand dunes.
The scorched desert that spans most of the planet has rolling sand dunes.
The boiling desert that spans most of the planet has rolling sand dunes.
The searing desert that spans most of the planet has rolling sand dunes.
```

### Example 2 - multiple words
You can have as many words as you want in a description or word. For example, let's add some change to the height of the sand dunes.

Here we have a new word file called `height.txt`
```
rolling
towering
tall
giant
large
low
short
little
```
Next we replace `rolling` with `<height>`. Our description now looks like this:
```
The <hot> desert that spans most of the planet has <height> sand dunes.
```
Some examples of descriptions we can get:
```
The warm desert that spans most of the planet has short sand dunes.
The hot desert that spans most of the planet has towering sand dunes.
The scorched desert that spans most of the planet has tall sand dunes.
```
By using only 2 `word` replacements and a single description, we can potentially get up to 40 unique descriptions where before we only had 1. I hope you can see the potential for creating more unique descriptions in a lot less time.

### Example 3 - words within words
You can have a `word` within a `word`. You can even have a `word` within a `word` within a `word` etc... If you use this creatively and effectively, the possibilities for descriptions are endless (pun intended).

For this example, let's take a look at the third description in our initial example.
```
Vast oceans cover the surface of this planet.
```
Let's change the terrain. 
```
<terrain> cover the surface of this planet.
```

This shows `terrain.txt`
```
<height> mountains
<height> cliffs and deep ravines
<oceans>
```
Here we have `oceans.txt`
```
deep oceans
shallow seas
dotted archipelagos
```
We might end up with:
```
towering mountains cover the surface of this planet.
short cliffs and deep ravines cover the surface of this planet.
dotted archipelagos cover the surface of this planet.
shallow seas cover the surface of this planet.
```

In the last 2 descriptions, the generator chose the line `<oceans>` which was then replaced with `dotted archipelagos` and `shallow seas` respectively. This is an example of a word within a word.

I look forward to seeing what you come up with!

## Word Properties
A `word` can have specific properties, such as planet sprites, attached to it when it is used. For example, you could make a planet that has an ocean description match up with a random ocean planet sprite. 

To create a `word properties` file to match up with a word, take the name of the word (ex `oceans`) and add `_properties` to the end of it (ex `oceans_properties`). The `_` underscore is required. 

The `words/` folder would look like this:
```
oceans.txt
oceans_properties.txt
```

**Every planet must have at least a sprite list and a landscape list attached to it**. If a planet doesn't have a planet sprite or landscape sprite, it won't work. To make this easy, there is a blank word called `<default>` which contains a sprite list and landscape list as a fallback in case your other words don't have sprites attached. To use this, just stick `<default>` somewhere in your description and everything will work just fine. 

If you want to add a property without adding any text to your description, just create an empty word with a properties file and reference the `<word>` in your description. This is how I did the `<default>` word.


### List of Word Properties
- `sprite_list` - `string` name of planet sprite list located in `config/planet config/planet sprites/`. Sprite lists from multiple `words` are additive - for example, if your planet description has both an ocean planet list and a forest planet list added from the word properties, the generator will select a random planet from either of the lists. Additive.
- `landscape_list` - `string` name of landscape list located in `config/planet config/landscape images/`. Additive.
- `attribute` - `string` name of an attribute to be added under the planet's `attribute` section. Examples in the base game include `near earth`, `textiles`, etc. Additive.
- `shipyard` - `string` name of shipyard for this planet. You **must** include quotes around the shipyard name if it has spaces. Additive.
- `outfitter` - `string` name of outfitter for this planet. You **must** include quotes around the outfitter name if it has spaces. Additive.
- `required reputation` - `int` required reputation to land on this planet. Not additive.
- `bribe` - `dec` decimal from 0-1, bribe required to land on this planet. Not additive.
- `security` - `dec` decimal from 0-1, security required to land on this planet. Not additive.
- `tribute` - `int` tribute from this planet. Not additive.
- `threshold` - `int` threshold for this planet. Not additive.
- `fleet` - `string`: `"fleet name" amount`. Type the fleet exactly as it would appear in a data file (this is read directly). Ex. `"Large Republic" 50`


# Planet Config
The planet config folder contains configuration related to planets, commodities, and fleets.
## Commodities
The `config/planet config/commodities/` folder contains a list of commodities to add to the galaxy based on system level. The file name is the name of the commodity **exactly** as it appears in game (commodities are Capitalized in game). Each file contains 5 lines, 1 for each system level. Each line contains a comma separated list of the `min` and `max` values for each commodity at this level.

Commodity Name.txt
```
min, max at level 1
min, max at level 2
min, max at level 3
min, max at level 4
min, max at level 5
```

Clothing.txt
```
140, 200
200, 260
260, 320
320, 380
380, 440
```
I have included all the in-game commodities so unless you are doing something fancy and adding new commodities, you shouldn't have to add or change the names of the files. However, you can change the min and max values for each commodity to get the commodity prices you want for your galaxy as the default ones are just placeholders.

## Fleets
The `config/planet config/fleets/` folder contains fleet files referenced in a galaxy config (under `level_x_fleets`). A fleets file can be named whatever you want, but keep it descriptive. When a fleets file is referenced, a random number of lines are selected by `level_x_fleets`. 

The file has the following format:
```
fleet name, min frequency, max frequency
```
Where `fleet name` is the name of the fleet (without quotes), and `min frequency` and `max frequency` are the min and max frequency of this fleet in game. Lower numbers translate to more frequent fleets in game.

## Landscape Images and Planet Sprites
### Landscape Images
The `config/planet config/landscape images` folder contains lists of landscape images.

For example:
```
beach1
beach2
etc
```

### Planet Sprites
The `config/planet config/planet sprites` folder contains lists of planet sprites.

For example:
```
cloud0
cloud1
etc
```

### Stars
Data for stars is stored in `000 stars.txt`. In the file, it contains a list of sprites and their habitable zones in the following format:
```
sprite, habitable zone
```
For example:
```
a0, 5000
k5, 425
m4, 230
```
You can have as many stars in here as you want, including custom sprites (provided you add them to the proper images folder for your plugin). If you want some stars to have a higher probability than others, copy paste them more times so they take up more lines and therefore have a greater chance of being selected.



## Planet Sprites Config
The `config/planet config/planet sprites config/` folder contains planet sprite configs. A planet sprites config file controls which planet sprite list to use for what habitable zone range. The planet sprites config file is referenced by `planet_sprites_config_file` in a galaxy config.

These configs adhere to the following format:
```
planet sprite list, min habitable zone, max habitable zone
```
For example:
```
lava, 0, .2
rock, .2, 1.5
dust, .5, 1
desert, .5, 1
ice, 1.5, 2
gas, 2, 100
```
This means that lava planets would spawn very close to the star, rocky planets after lava planets to about half way to the outer edge of the habitable zone, dust and desert planets in the inner habitable zone, icy planets in the outer habitable zone, and gas giants in the outer solar system.

You can have as many lines and planet lists as you want, but just make sure you won't have a gap in numbers (ex. `0, .2` then `.3, 1` as planets at `.25` would not be assigned a sprite and would break)

### Habitable Zone
The habitable zone of a star is defined in `000 stars.txt`. The inner edge of the habitable zone is `.5`, the center is `1`, and the outer edge is `2`. 

# Finishing up
Once you are finished configuring everything, head back to the root folder and run `generate galaxy.py`. Your finished galaxy will be outputted to the `output/` folder. 

# Closing Thoughts
Thank you for taking the time to read this guide! I hope you find it helpful! If you have any questions, feel free to ping me @Nucleartaxi in the content-creating channel on the Endless Sky Discord.