Welcome to the AddOn_SomeStuff wiki!
[FAQ](https://github.com/kuvbur/AddOn_SomeStuff/wiki/FAQ)

![Пример 1](https://github.com/kuvbur/AddOn_SomeStuff/blob/master/wiki/all.PNG)
![Пример 2](https://github.com/kuvbur/AddOn_SomeStuff/blob/master/wiki/all_ENG.PNG)

### Why this addon?
The addon solves several highly specialized tasks. 
1. Combining the world of properties and GDL parameters. By standard means, it is impossible to output the value of the GDL object parameters to properties, as well as use the property value in the GDL code.
2. Flexible numbering of elements according to criteria. An analogue of the ID Manager, but with flexible criteria settings and entry of the position in the properties. 
3. The derivation of the composition of structures into properties, including for complex profiles in any given section. This is not possible by regular means.
4. Summation of values. Similar to the standard summation function in Interactive Catalogs, but stores the sum in properties, can be used for remote labeling or calculations.
5. Checking the correctness (presence of a fractional part) of the coordinates and angles of the elements, as well as displaying coordinates in properties.
6. Output the length of the morph line.
7. Determining the cardinal directions for walls and openings.
8. Rounding dimensions, writing formulas to dimensions (for example, 6x100=600).
8. Copying IFC properties to regular properties.
9. Writing and reading project data to the element properties.

### The addon is installed, but nothing works. What to do?
It is necessary to go through the points and check if everything is being done.
1. The item is classified. About classification and its creation [read here](https://help .graphisoft.com/AC/25/RUS/index.htm#t=_AC25_Help%2F045_PropertiesClassifications%2F045_PropertiesClassifications-1.htm%23XREF_15029_Element_Properties&rhsearch=%D0%BA%D0%BB%D0%B0%D1%81%D1%81%D0%B8%D1%84%D0%B8%D0%BA%D0%B0%D1%86%D0%B8%D1%8F&rhsyns=%20)
2. The flag property is available for the element. The flag property is a property whose description specifies Sync_flag. Available - means that this property is visible in the element parameters. Learn more about the setup [written тут](https://github.com/kuvbur/AddOn_SomeStuff/wiki/%D0%A1%D0%B8%D0%BD%D1%85%D1%80%D0%BE%D0%BD%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F-%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D0%BE%D0%B2-%D0%B8-%D1%81%D0%B2%D0%BE%D0%B9%D1%81%D1%82%D0%B2#%D0%BA%D0%BE%D0%BF%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D0%B7%D0%BD%D0%B0%D1%87%D0%B5%D0%BD%D0%B8%D0%B9-%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D0%B0-%D0%B2-%D1%81%D0%B2%D0%BE%D0%B9%D1%81%D1%82%D0%B2%D0%B0-%D0%BF%D1%80%D0%B8%D0%BC%D0%B5%D0%BD%D0%B8%D0%BC%D0%BE-%D1%82%D0%BE%D0%BB%D1%8C%D0%BA%D0%BE-%D0%B4%D0%BB%D1%8F-%D0%B1%D0%B8%D0%B1%D0%BB%D0%B8%D0%BE%D1%82%D0%B5%D1%87%D0%BD%D1%8B%D1%85-%D1%8D%D0%BB%D0%B5%D0%BC%D0%B5%D0%BD%D1%82%D0%BE%D0%B2-%D0%BE%D0%BA%D0%BE%D0%BD-%D0%B4%D0%B2%D0%B5%D1%80%D0%B5%D0%B9-%D0%B7%D0%BE%D0%BD)
3. The flag property has the value TRUE
4. Check the syntax of the description of the property to which the parameter value is copied (the property in the description of which Sync_from is specified). The brackets must be curly. You can copy the description [отсюда](https://github.com/kuvbur/AddOn_SomeStuff/wiki/%D0%A1%D0%BF%D0%B8%D1%81%D0%BE%D0%BA-%D0%B2%D0%BE%D0%B7%D0%BC%D0%BE%D0%B6%D0%BD%D1%8B%D1%85-%D0%BA%D0%BE%D0%BC%D0%B0%D0%BD%D0%B4-%D0%B2-%D0%BE%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D1%8F%D1%85-%D1%81%D0%B2%D0%BE%D0%B9%D1%81%D1%82%D0%B2) by substituting the desired parameter.
5. If tracking is disabled (the Track button is not active), the addon is launched manually. You need to select the items and click Synchronize selected.

### Does the addon work with materials? Is it possible to add a formula to a material property?
At the moment, the addon can only extract the composition of the structure (including the thickness of the layer), the volume and area of the components (materials) of the structures are not available for it. About the extraction of the composition, you can [read тут](https://github.com/kuvbur/AddOn_SomeStuff/wiki/%D0%92%D1%8B%D0%B2%D0%BE%D0%B4-%D1%81%D0%BE%D1%81%D1%82%D0%B0%D0%B2%D0%B0-%D0%BA%D0%BE%D0%BD%D1%81%D1%82%D1%80%D1%83%D0%BA%D1%86%D0%B8%D0%B8).
