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
- `level_1_description` - `string` name of text file in `config/description config/descriptions` to use for planet descriptions in level 1 systems.
- `level_2_description` - `string` name of text file in `config/description config/descriptions` to use for planet descriptions in level 2 systems.
- `level_3_description` - `string` name of text file in `config/description config/descriptions` to use for planet descriptions in level 3 systems.
- `level_4_description` - `string` name of text file in `config/description config/descriptions` to use for planet descriptions in level 4 systems.
- `level_5_description` - `string` name of text file in `config/description config/descriptions` to use for planet descriptions in level 5 systems.

- `level_1_spaceport` - `string` name of text file in `config/description config/descriptions` to use for spaceport descriptions in level 1 systems.
- `level_2_spaceport` - `string` name of text file in `config/description config/descriptions` to use for spaceport descriptions in level 2 systems.
- `level_3_spaceport` - `string` name of text file in `config/description config/descriptions` to use for spaceport descriptions in level 3 systems.
- `level_4_spaceport` - `string` name of text file in `config/description config/descriptions` to use for spaceport descriptions in level 4 systems.
- `level_5_spaceport` - `string` name of text file in `config/description config/descriptions` to use for spaceport descriptions in level 5 systems.







## Characteristics
Contains other misc properties such as which names to use and the galaxy's government.