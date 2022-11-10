
    Sync_flag - specifies a flag property that allows you to disable synchronization for this element
    Sync_class_flag - Specifies a flag property to disable element classification assignment**

Synchronization within the properties of a single object

    Sync_from{PARAMETER_NAME} - copy the value of the GDL parameter to the property (property name in Latin, look in the GDL editor)

    Sync_from{PARAMETER_NAME, IGNORE_VALUES} - the same, but with the ability to set values ​​that do not need to be written

    Sync_from{description:PARAMETER_DESCRIPTION} - copy the value of the GDL parameter to the property (display name of the GDL parameter, can be in Cyrillic)

    Sync_from{description:PARAMETER_DESCRIPTION, IGNORE_VALUES} - the same, but with the ability to set values ​​that do not need to be written

    Sync_from{symb_pos_x}, Sync_from{symb_pos_y}, Sync_from{symb_pos_z} - get element coordinates

    Sync_from{Property:GROUP_NAME/PROPERTY_NAME} - copy the value of another parameter

    Sync_from{Property:GROUP_NAME/PROPERT_NAME, IGNORE_VALUES} - the same, but with the ability to set values ​​that do not need to be written

    Sync_from{IFC:PROPERTY_NAME} - copies the value of an IFC property

    Sync_from{Morph:L} - copies the length of the morph line**

    Sync_to{id} - Copies the property value to the element ID

    Sync_class - Sets the classification according to the given property**

** for addon versions 1.4 and higher
Synchronization of properties of hierarchical structures (fence, curtain wall)
Rounding dimensions

Create a new property in the project info called Addon_Dimensions. Write rules with delimiter ;

Possible values:

    "LAYER" - MULTIPLICITY_MM, FEATHER_TEXT_CHANGED, FLAG_CHANGED_CONTENT

    "LAYER" - MULTIPLICITY_MM, PEN_TEXT_CHANGED, <FORMULATION>

    "LAYER" - MULTIPLICITY_MM, PEN_TEXT_CHANGED, CONTENT_CHANGED_FLAG, <FORMULATION>

The search is based on the content of the layer name, i.e. you can write only part of the name. All dimensions that are not multiples of the specified value change color to PEN_TEXT_CHANGED. If the content change flag is zero, no text will be replaced.

For example, ".KZh" - 5, 20, 0 will select (but not change) all dimensions not multiples of 5mm, lying on the layer containing ".KZh" will be highlighted in red (pen 20)