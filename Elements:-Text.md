# Text

The `Text` element unsurprisingly produces text on the screen. It is the first implementation of surfaces within Pivionics. You can specify the filename of a font to use and the size, and the text will then be freely rotatable and relocatable.

While basic scaling of surfaces is supported, there is no anti aliasing or similar enhancements, so you will get some pretty nasty results when scaling surfaces including `Text` and it is a good idea to avoid scaling and instead change the dimensions of the `Text` if you need to resize it.

You can set the text property (which defines what characters will be displayed) by using the [[text:Commands:-text]] command.

## Properties

The following `Element` properties are used:
* `cx` and `cy` which define where the centre of the `Text` should appear in pixels
* `width` and `height` has no effect
* `angle` which defines the angle at which the `Text` should appear in radians. 
* `arc` has no effect
* `xscale` and `yscale` which define the scaling for the `Circle` as a ratio (eg 0.5 is half the size and 2.0 is twice the size); using scaling on surfaces such as `Text` elements is not recommended.
* `thickness` has no effect
* `sections` and `subsections` have no effect
* `color` which defines, as a 4-byte integer, what colour the `Box` should be

You can use the `set` command in **pivedit** to alter these properties.

In addition, all elements also have a `name` (set by the `name` command), a `string` (set by the `text` command) and a set of attributes which vary from element type to element type (set by the `attr` command).

## Attributes

Two attributes are used by `Text`:

* `font` is the filename and path for the font you wish to use. The default will be Monofonto which is included with Pivionics.
* `fontsize` is an integer representing (font depending) the vertical size of the letters in pixels