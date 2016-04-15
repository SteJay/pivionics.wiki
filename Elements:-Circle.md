# Circle

The `Circle` element is a bit of a misnomer, as what it actually produces is a regular polygon of the given number of sides - provided this number (set by `sections`) is sufficiently high, however, the end result will be indistinguishable from a circle - the reason the name `Circle` was used is that it uses the original drawing method I learned for drawing circles (before they were a part of BASIC APIs!) and I have always found it the most flexible.

## Properties

The following `Element` properties are used:
* `cx` and `cy` which define where the centre of the `Circle` should appear in pixels
* `width` and `height` which define the radius of the circle. Please note that you should only use `width` alone to define a radius specifically; if you specify both it will be taken as a Cartesian conversion, essentially creating a circle that completely encompasses a box of twice those dimensions.
* `angle` which defines the angle at which the `Circle` should appear in radians. This won't have much of an effect if the `arc` is set to PI*2 (360 degrees), but where the `arc` is less this will be where the 'mouth of the pacman will finish' (where the leading edge of the arc will be).
* `arc` which defines the arc over which the `Circle` will be drawn in radians
* `xscale` and `yscale` which define the scaling for the `Circle` as a ratio (eg 0.5 is half the size and 2.0 is twice the size). This can be used to create ellipses.
* `thickness` which defines how thick (in pixels) the `Circle` should be; this is used when drawing an inside edge such as when `drawmode` is set to `torus`.
* `sections` and `subsections` which defines how the `Circle` should be divided up. Setting `sections` will define the number of angles within the `Circle`, so setting `sections = 6` would draw a hexagon. `subsections`, on the other hand, will split each of these angles into the number set, so `sections = 6 subsections = 2` would still draw a hexagon, but with each side split into two.
* `color` which defines, as a 4-byte integer, what colour the `Circle` should be

You can use the `set` command in **pivedit** to alter these properties.

In addition, all elements also have a `name` (set by the `name` command), a `string` (set by the `text` command) and a set of attributes which vary from element type to element type (set by the `attr` command).

## Attributes

The `Circle` uses the attribute `drawmode`, which can be any of the following strings:

* `outline` which draws a thin (one pixel) line around the circumference of the `Circle`.
* `filled` which draws a series of connected, filled triangles making a solid surface
* `torus` which draws a torus (ring) of the specified `thickness`
* `triangle` which is the same as torus, but misses out the last inner point in each `subsection` to draw a triangle
* `triangle2` which is the same as `triangle` but with the other inner point missing
* `outlinetriangle` which is the same as `triangle` but draws an outline of each triangle instead of filled
* `outlinetriangle2` which is the same as `triangle2` but draws the outline of each triangle instead of filled
* `hourglass` which draws lines connecting every point in a `torus` except for the radials
* `crisscross` which draws lines connecting every point in a `torus` including the radials

All of these properties can be listed for an element in **pivedit** by using the `examine` command. 

## Examples

    add Circle { width = 590 arc = deg 270 angle = deg -45 thickness = 50 sections = 36 attr drawmode torus }
    add Circle { 
        set cy -345 
        set width 590 
        set angle deg 45 
        set arc deg 90 
        set thickness 50 
        set sections 36 
        attr drawmode hourglass 
    } 
