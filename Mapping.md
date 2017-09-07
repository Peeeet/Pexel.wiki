# Mapping Modules

## Grid
* Like an LED Wall Panel
* Input TOP - background / raster
* Output TOP - remap TOP (red / green)? or remapped raster?
* Arrangement
  * Ordering - Ramping or Sawtooth (X, Y)
  * Start Point (Left / Right, Top / Bottom)
  * Qty of Pixels (X, Y)
* Sampling
  * Start Point (X, Y)
  * Qty of Pixels (X, Y)
* Advanced
  * Visualization of sample area
  * Visualization of arrangement order?
  * Area of Influence for each individual point? for matching sizes of real life LED elements... maybe in non-linear mapping or maybe per mapping module aka done beforehand with resolution / fit TOPs


## Point and Click
* non-linear
* left click = add a point
* right click = delete last point
* something else (middle click?) = delete all points?
* scale sampling area?
* visualize sample area and chain?

## Automatic
* non-linear
* same idea as point and click, but done using blob tracking
* must be controlling LEDs to map
* must have camera input as background to blob track
* camera should have brightness / gain control