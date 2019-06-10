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

Inside a button:

* Rectangle
  * background
    * Color: 20%, 40%, 60%, 80%
    * Alpha: 50%?
  * foreground
    * Color: 20%, 40%, 60%, 80%
    * Alpha: 50%?