For LED strands, there can be at least two types of mapping (so far): Linear and UV mapped.

So far (for the most part) maps have fit into the 256x256 default texture size in TouchDesigner.
This means strands have typically not been longer than 256 pixels long, and UV mapped inputs have fit into a 256x256 area (which lines up nicely with 256 values for each color used in a Remap TOP input)

Linear mapping lends itself better to chases and sectional control.

Longer term, linear mapping should be done by making smaller textures of the needed size and then overlaying onto the final raster size.  This should allow resizing or moving the map arbitrarily later without having to change all the settings on anything going backwards.