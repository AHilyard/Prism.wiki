## Developer Documentation

### Class Documentation

#### item.ItemColors
This class allows you to easily extract the name color of the given item stack.  Name colors can be specified in many different ways, and this class should be able to handle them all.  
Call the `getColorForItem(ItemStack item, TextColor defaultColor)` method to get the name color.  This method checks the following, in order, to extract the name color: 
* ItemStack DisplayName style color
* Item Name style color
* Item HoverName style color
* Item HoverName color-code specified color
* Item HoverName single-character embedded color (uses first found)

If no color has been found yet:
* Color of first line of fully-rendered tooltip
* Default color

#### text.DynamicColor
This class extends from Minecraft's TextColor class.  To achieve this, Prism makes TextColor no longer a final class.  This means that anywhere TextColor is used, you may use a DynamicColor instead to add functionality.

* Animation <br/>
You can create an animated color by using one of the constructors that takes a list of colors: <br/>
`DynamicColor(List<IColor> values, float duration)`, `DynamicColor(List<IColor> values, float duration, String name)`<br/>
This will result in a color that smoothly fades from one color in the provided list to the next, completing the full list in the given duration (in seconds).  Once the last color is displayed, it will fade back to the starting color and repeat the process.

* Factory methods <br/>
There are many factory methods to quickly and easily create colors given color components.  These factory methods all have int and float versions, where the int versions take values from 0-255 (except hue, which is 0-359) and the float versions take values from 0.0 to 1.0:
  * `fromRGB`
  * `fromARGB`
  * `fromHSV`
  * `fromAHSV`

* Component getters <br/>
Convenient getters to easily access components of a color in RGB or HSV color models.  For animated colors, these will retrieve the currently-displayed color's components.
  * `alpha()`
  * `red()`
  * `green()`
  * `blue()`
  * `hue()`
  * `saturation()`
  * `value()` - Note that the `getValue()` method will instead retrieve the (current) underlying color's full ARGB int value, don't confuse the two.

#### util.ColorUtil
This class contains many utility methods, most of which are used elsewhere throughout the library.

* Color Model conversion methods <br/>
There are several methods that convert from HSV to RGB and vice-versa, accepting either integer or float component variants.  Methods that convert to RGB or ARGB return an integer value representing the full color.  Methods that convert to HSV or AHSV return an array of floats containing HSV or AHSV components in the range 0.0 - 1.0.  All methods that don't accept an alpha value assume full (0xFF / 1.0) alpha. <br/>
  * `HSVtoRGB`
  * `AHSVtoARGB`
  * `RGBtoHSV`
  * `ARGBtoAHSV`

* Component combiner methods <br/>
These methods simply accept either ARGB or RGB components and return the full color as an integer value. <br/>
  * `combineARGB`
  * `combineRGB`

#### util.ConfigHelper
The ConfigHelper class contains helpful methods when adding configuration options for mods that utilize Prism. <br/>
* `colorFormatDocumentation`<br/>
This function returns a list of `ColorFormatDocumentation` records, each of which hold a name, description, and list of examples.  Each of these records describes one accepted format that Prism understands for describing a color.  These records can be used to add automatic documentation to any mod's configuration page to describe accepted color formats for color options. See "color format options" section for a list of currently-supported options.<br/>
* 

