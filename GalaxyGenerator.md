# About
The galaxy generator allows you to generate fully featured galaxies. This page will cover the many configurable options available to you to create the perfect galaxy the way you want it.

# Galaxy Configs
Galaxy configs are placed in the `config/galaxy config/` folder. One galaxy is generated per config file and you can have as many config files as you want. To create a new config file, simply copy an existing config file and change the desired values.

Configs look something like this:
```
name_of_property
value
```
In other words, the first line is the name of the property, and the value is either a string or a number (depending on the property). For example:
```
galaxy_seed
123
```
The galaxy seed for this galaxy config would be 123.

Additional text after the property name (ex. galaxy_seed) is ignored, so sometimes there are helpful comments. This config would function identically to the example above:
```
galaxy_seed - changes which seed this galaxy config uses for generation
123
```

### Types of Inputs
This list shows the types of inputs a property may accept.
- `int` means it accepts an integer (a whole number), for example `12` or `257`. Some numbers are rounded in the generator before they are outputted. If this happens, it will be specified in the comment. 
- `dec` means it accepts a decimal number, for example `.2` or `1.5`. If the input only accepts values in a specific range, this will be specified in the comment. For example, 
- `string` means it accepts a string (text). If the input accepts a string, the comment will tell you if it requires specific strings as inputs. For example, `system_level_generation_type` only accepts the strings `random` and `radial`.

# Properties in Galaxy Configs
This section will describe all of the properties in a galaxy config and how to use them. Also see the list below for the types of inputs each property accepts.



## System Placement
These settings within a galaxy config change how systems are placed.
- `galaxy_seed` - `int` changes which seed this galaxy config uses for generation.