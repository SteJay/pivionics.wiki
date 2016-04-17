# Irregular

Draws an `Irregular` polygon chain. This is done via its `points` **attribute** - see below for the full description of this special attribute. 

## Properties

The following `Element` properties are used:
* `cx` and `cy` which define where the centre (0,0 point) of the `Irregular` should appear in pixels
* `width` and `height` have no effect
* `angle` which defines the angle at which the `Irregular` should appear in radians.
* `arc` has no effect
* `xscale` and `yscale` which define the scaling for the `Irregular` as a ratio (eg 0.5 is half the size and 2.0 is twice the size).
* `thickness` has no effect
* `sections` and `subsections` have no effect
* `color` which defines, as a 4-byte integer, what colour the `Irregular` should be

You can use the `set` command in **pivedit** to alter these properties.

In addition, all elements also have a `name` (set by the `name` command), a `string` (set by the `text` command) and a set of attributes which vary from element type to element type (set by the `attr` command).

## Attributes

### drawmode
The `Irregular` uses the attribute `drawmode`, which can be any of the following strings:

* `outline` or `wireframe` which draws a thin (one pixel) line around the individual polygons of the `Irregular`.
* `filled` which draws a series of connected, filled polygons making a solid surface
* `hourglass` which draws lines connecting every point in each polygon, except the sides of quads.
* `crisscross` which draws lines connecting every point in each polygon.

All of these properties can be listed for an element in **pivedit** by using the `examine` command. 

### points

The `points` attribute is a string of comma-separated points or points pair separated with a tilde (~). This warrants a little explanation.

Between tildes, you can specify either one or two points - two comma-separated numbers or four comma separated numbers. A line or polygon will be drawn between each of these co-ordinates, depending on how many points there are to work with. Here are a few examples:

`attr points 0,0~0,10` will draw a line from 0,0 to 0,10
`attr points 0,0~0,10,10,10` will draw a triangle between points (0,0),(0,10),(10,10)
`attr points 0,0,10,0~0,10,10,10` will draw a square with the top left corner 0,0 and the bottom right corner 10,10

It's important to realise that an `Irregular` draws point to point, point to points or points to points in this manner. Here's an arrow pointing upwards towards the centre point (`cx`,`cy`):

`attr points 0,0~-10,10,10,10~0,10~0,100`
 
Notice how this goes from a single point 0,0 to a double point -10,10,10,10 forming the arrow head. From here it merges to a point 0,10 (this will actually draw a zero-thickness triangle because it has the previous two points and a single point, but you won't see it), and then draws a line from there to 0,100.

Be careful when editing points; at the time of writing the string is assumed to be well formed, you'll kill the program if you don't provide numbers, for instance.

It's also worth noting that if you provide some other number of parameters than two or four, the point will be ignored entirely.