* `Sync_flag`- specifies a flag property that allows you to disable synchronization for this element. The property must be of Boolean type.

## Synchronization within the properties of a single object

Sync_from - reads values FROM another location and writes them to the current property. Sync_to - writes the value of the current property to another location.

* `Sync_from{PARAMETER NAME}` - copying the value of the GDL parameter to the property (property name in Latin, look in the GDL editor)

* `Sync_from{PARAMETER NAME; IGNORED VALUES}` - the same, but with the ability to set values that do not need to be recorded

* `Sync_from{description:PARAMETER DESCRIPTION_}` - copying the value of the GDL parameter to the property (the display name of the GDL parameter may be Cyrillic)

* `Sync_from{description:PARAMETER DESCRIPTION_; IGNORED VALUES}` - the same, but with the ability to set values that do not need to be recorded

* `Sync_from{Property:GROUP_NAME/PROPERTY_NAME}` - copying the value of another parameter

* `Sync_from{Property:GROUP_NAME/PROPERTY_NAME; IGNORED VALUES}` - the same, but with the ability to set values that do not need to be recorded

* `Sync_from{IFC:PROPERTY NAME}` - copies the value of the IFC property

* `Sync_to{id}` - copies the property value to the element ID

* _v1.6_ `Sync_to{PARAMETER NAME}` - copies the property value to the GDL parameter of the element

### _v1.69_ Array processing

* `Sync_from{PARAMETER NAME; uniq}` - Output of unique array values (for text properties) or sums (for numbers)

* `Sync_from{PARAMETER NAME; sum}` - Output of concatenated array values (for text properties) or sums (for numbers)

* `Sync_from{PARAMETER NAME; max}` - The maximum value of the array

* `Sync_from{PARAMETER NAME; min}` is the minimum value of the array

If necessary, specify the range of reading arrays - specify first the values for rows, then for columns, in the format `(FIRST_STRING, LAST ROW)(FIRST COLUMN, LAST COLUMN)`. For example, the entry `Sync_from{PARAMETER NAME; unic(1,3)}` outputs unique values that range from the first to the third line inclusive. You can also use GDL object parameters when setting the range, for example `Sync_from{PARAMETER NAME; unic(1,nrow)}`

### _v1.6_ Coordinate processing

Handles the following types - Window, Door, Wall, Beam, Column, Object, Zone
For curtain wall panels, returns the center of the panel (x, y, z), for a column or object, returns the center of the column (x, y), and otm. bottom (z), for the zone - the center of the zone (x, y, without a mark, z is always 0)

* `Sync_from{symb_pos_x}`, `Sync_from{symb_pos_y}`, `Sync_from{symb_pos_z}` - coordinates of the element (for walls and beams - the starting point)

* `Sync_from{Coord:symb_pos_x}`, `Sync_from{Coord:symb_pos_y}`, `Sync_from{Coord:symb_pos_z}` - coordinates of the element (for walls and beams - the starting point)

* `Sync_from{Coord:symb_pos_sx}`, `Sync_from{Coord:symb_pos_sy}` - coordinates of the beginning of the element (for walls and beams)

* `Sync_from{Coord:symb_pos_ex}`, `Sync_from{Coord:symb_pos_ey}` - coordinates of the end of the element (for walls and beams)

* `Sync_from{Coord:symb_rotangle}` - output the rotation angle

* `Sync_from{Coord:symb_rotangle_mod5}`, `Sync_from{Coord:symb_rotangle_mod10}`, `Sync_from{Coord:symb_rotangle_mod45}`, `Sync_from{Coord:symb_rotangle_mod90}`, `Sync_from{Coord:symb_rotangle_mod180}` is the result of an integer angle divisions

* `Sync_from{Coord:north_dir}` - the angle between the element and the north of the project. Outputs -1 for objects and zones.

* _v1.69_ `Sync_from{Coord:north_dir_str}` - Orientation to the cardinal directions, for walls and openings. The data type is a string. Outputs a blank line for objects and zones.

* _v1.70_ `Sync_from{Coord:north_dir_eng}` - Orientation to the cardinal directions (in English), for walls and openings. The data type is a string. Outputs a blank line for objects and zones.

**Checking for the presence of a fractional part in coordinates/angle**

The function returns TRUE if the fractional part is missing and FALSE if the fractional part is greater than the tolerance.

The tolerances are 0.001 mm for coordinates and length, 0.00001 degrees for angles.

There are two ways to disable coordinate tracking - by disabling synchronization completely (setting the value of the flag property to FALSE), or create a Boolean property with the description `Sync_correct_flag` and set it to FALSE. In this case, only verification of the presence of a fractional part for this element will be disabled, the rest of the synchronization will work.

* `Sync_from{Coord:symb_pos_correct}` - general X and Y check for start and end

* `Sync_from{Coord:symb_pos_x_correct}`, `Sync_from{Coord:symb_pos_y_correct}`

* `Sync_from{Coord:symb_pos_sx_correct}`, `Sync_from{Coord:symb_pos_sy_correct}` - checking the beginning of the element (for walls and beams)

* `Sync_from{Coord:symb_pos_ex_correct}`, `Sync_from{Coord:symb_pos_ey_correct}` - checking the end of the element (for walls and beams)

* `Sync_from{Coord:symb_rotangle_fraction}` - fractional part of the rotation angle 

* `Sync_from{Coord:symb_rotangle_correct}` - the presence of a fractional part of the rotation angle of the element with a tolerance of 0.00001

* `Sync_from{Coord:symb_rotangle_correct_1000}` - presence of a fractional part of the rotation angle of the element with a tolerance of 0.001

### _v1.6_ Entry in the properties of the project location data

* `Sync_from{Glob:GLOB_NORTH_DIR}`

* `Sync_from{Glob:GLOB_PROJECT_LONGITUDE}`

* `Sync_from{Glob:GLOB_PROJECT_LATITUDE}`

* `Sync_from{Glob:GLOB_PROJECT_ALTITUDE}`

* `Sync_from{Glob:GLOB_SUN_AZIMUTH}`

* `Sync_from{Glob:GLOB_SUN_ALTITUDE}`

### _v1.6_ Entry in the project information

*` Sync_to{Info:PROPERTY NAME}` - Record the value of the property in the user property of the project information. It only works when all items are synchronized, or when selected items are synchronized.

### _v1.6_ Processing of morphs-lines

* `Sync_from{Morph:L}` - the total length of the morph line

* `Sync_from{Morph:Lx}`, `Sync_from{Morph:Ly}`, `Sync_from{Morph:Lz}` - length along the corresponding axis

* `Sync_from{Morph:Max_x}`, `Sync_from{Morph:Max_y}`, `Sync_from{Morph:Max_z}` - maximum coordinate

* `Sync_from{Morph:Min_x}`, `Sync_from{Morph:Min_y}`, `Sync_from{Morph:Min_z}` - minimum coordinate

* `Sync_from{Morph:A}`, `Sync_from{Morph:B}`, `Sync_from{Morph:ZZYZX}` - similar to the dimensions of the bibl. element, can be used to output overall dimensions

### Processing the composition of structures

[Example video](https://www.youtube.com/watch?v=4k18thw7Gso)

* `Sync_from{Material:Layers; " PATTERN_LINE "}`

* _v1.6_ `Sync_from{Material:Layers,NUMBER_THE PEN; " PATTERN_LINE "}` - to extract information about the composition of the multilayer profile at the intersection with the line with the specified pen number. The order of the layers is determined by the location of the circle.

* _v1.70_ `Sync_from{Material:Layers_inv; " PATTERN_LINE "}` - inversion of the layer order

* _v1.70_ `Sync_from{Material:Layers_auto; " TEMPLATE STRING "}` - auto-inversion of the layer order (layers are displayed in the same order as they are displayed when previewing the cross section)

## Synchronization of properties of hierarchical structures (curtain wall, elements in the zone)

Similarly to synchronization within a single element, with the addition of the _sub suffix, for example Sync_from_sub{Property:GROUP_NAME/PROPERTY_NAME}, written in the curtain wall will read the property from the nested element (panel, frame, accessory). Sync_to_sub works similarly{Property:GROUP_NAME/PROPERTY_NAME}

## Reset the property value to the default value

* `Sync_reset` - Resets the property everywhere - in the placed elements, in favorites, on layouts - everywhere. Synchronization of the resettable property is disabled while Sync_reset _ is in the description, it does not work in the AC27 version_ 

## Rounding up the sizes
Create a new property named Addon_Dimensions in the project information. Write rules with a separator ;

Possible values:
* "LAYER" - MULTIPLICITY_MM, PER_TEXT_CHANGED, FLAG_EXPRESSION_CONTAINABLE

* "LAYER" - MULTIPLICITY_MM, PER_TEXT CHANGED, <FORMULA>

* "LAYER" - MULTIPLICITY OF MM, PER_TEXT CHANGED, FLAG_CONTAINABLE CHANGE, <FORMULA>

The search is based on the contents of the layer name, i.e. you can write only part of the name. All sizes that are not multiples of the specified value change color to the PER_TEXT CHANGED. If the content change flag is zero, the text will not be replaced.

For example, ".KJ" - 5, 20, 0 will highlight (but not change) all sizes not divisible by 5mm lying on the layer containing ".QJ" will be highlighted in red (pen 20)

## Renumbering

* `Renum_flag{property name with rule}`
* `Renum_flag{name of the property with the rule ; NULL}` (if the property with the position is textual and it is necessary to add zeros to the position taking into account the breakdown)
* _v1.6_ `Renum_flag{name of the property with the rule ; SPACE}` (if the property with the position is text and it is necessary to add spaces to the position taking into account the breakdown)
* `Renum_flag{name of the property with the rule ; ALLNULL}` (if the property with the position is text and it is necessary to add zeros to the position WITHOUT taking into account the breakdown)

The data type of the flag property:

* The criterion of compliance (TRUE/FALSE)

* _v1.6_ A set of parameters with the values Add, Renumber, Exclude

**A property for a position in one of the formats**
* `Renum{name of the criterion property}`
* `Renum{name of the criterion property; name of the breakdown property}`

_v1.6_ Instead of the criterion property and the breakdown property, the parameters of library elements can be used

## Summation
Numerical values are summed up, text values are combined only unique values. By default, the separator is a semicolon.
The summation flag is not required, the values of all selected elements are summed up.
* `Sum{summable property; criterion property}`
* `Sum{summable property; criterion property; separator}` to specify a separator other than ;