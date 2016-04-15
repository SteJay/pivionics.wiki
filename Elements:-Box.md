# Box

The `Box` draws a rectangle of the specified `width` and `height`.

## Properties

The following `Element` properties are used:
* `cx` and `cy` which define where the centre of the `Box` should appear in pixels
* `width` and `height` which define the width and height of the `Box` in pixels.
* `angle` which defines the angle at which the `Box` should appear in radians. 
* `arc` has no effect
* `xscale` and `yscale` which define the scaling for the `Circle` as a ratio (eg 0.5 is half the size and 2.0 is twice the size).
* `thickness` has no effect
* `sections` and `subsections` which defines how the `Box` should be divided up. `sections` defines the number of horizontal sections, `subsections` defines the number of vertical ones.
* `color` which defines, as a 4-byte integer, what colour the `Box` should be

You can use the `set` command in **pivedit** to alter these properties.

In addition, all elements also have a `name` (set by the `name` command), a `string` (set by the `text` command) and a set of attributes which vary from element type to element type (set by the `attr` command).

## Attributes

The `Box` uses the attribute `drawmode`, which can be any of the following strings:

* `outline` which draws a thin (one pixel) line around the edges of the `Box`.
* `filled` which draws a series of connected, filled quads making a solid surface
* `triangle` which draws a filled triangle inside each subdivision
* `triangle2` which draws a filled triangle (sloping the other way to `triangle`) in each subdivision
* `outlinetriangle` which is the same as `triangle` but draws an outline of each triangle instead of filled
* `outlinetriangle2` which is the same as `triangle2` but draws the outline of each triangle instead of filled
* `hourglass` which draws lines connecting every point in each subdivision except the vertical lines
* `crisscross` which draws lines connecting every point in each subdivision including the vertical lines

All of these properties can be listed for an element in **pivedit** by using the `examine` command. 