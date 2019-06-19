## Color Scheme
Grey in 3 shades?:
* 25%
* 50%
* 75%

or in 4 shades?:
* 0% --- 000
* 20% -- 051
* 40% -- 102
* 60% -- 153
* 80% -- 204
* 100% - 255

Don't use colors for indicators? Save color for external attributes.
Use Symbols for indicators?  Tough to do reliably in TD

## Statuses

* "Off" or "On" - AKA panel "state"
* "Inside" or "Outside" - AKA panel "inside"
* "Pressed" or "Released" - AKA panel "select"

Never use 0 or 100%?  100% should be reserved for borders and text.  0% should be reserved for non-existant / blank background.

* 20% - Off Outside?
* 40% - Off Inside?
* 60% - On Outside?
* 80% - On Inside?

Indicators / Symbols:

* On or Off
* Checked or Unchecked?
* Locked or Unlocked
* Plus or Minus
* Up, Down, Left, Right
* Tall(er), Short(er), Thinn(er), Wide(er)
* Transport Controls:
  * Play - Arrowhead pointing to the right. (pointing left for play backwards)
  * Pause - Two vertical bars.
  * Stop - Square or octagon.
  * Rewind - Two Arrowheads pointing left. (three for faster)
  * Forward - Two Arrowheads pointing right. (three for faster)
  * Next - Vertical bar and then arrowhead pointing right?
  * Previous - Arrowhead pointing left and then vertical bar?
  * First - Arrowhead pointing right and then vertical bar?
  * Last - Vertical bar and then arrowhead pointing left?


Inside a button:

* Rectangle
  * background
    * Color: 20%, 40%, 60%, 80%
    * Alpha: 50%? Panel BG will be 100% alpha
  * fill
    * Color: 20%, 40%, 60%, 80%
    * Alpha: 50%? Panel BG will be 100% alpha
  * border? use for inside?
    * Color:
    * Alpha:
    * Width:
    * Offset:
  * Corner Radius - probably not...
  * Sizes - should be even, despite aspect ratio, so use 'pixels' as unit
    * TOP Resolution: `parent().width` by `parent().height`
    * Rectangle Size:
      * Width: `parent().width-(parent().width/10)`
      * Height: `parent().height-(parent().width/10)`