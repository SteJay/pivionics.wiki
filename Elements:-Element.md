# Element

The `Element` is one basic unit of display; it could represent a `Circle`, `Box` or `Text` for example. The `Element` itself (as opposed, for instance, to a `Circle`) is a base class and shouldn't be used by itself.

Instead, use one of the types derived from this class which include actual functionality. It's worth noting that **pivedit** does not include the `Element` as a usable type (because it does not register a creator function).

## Properties

An `Element` inherently has the following properties, which are therefore available to all derived element types (although there is no guarantee they will be used):
* `cx` and `cy` which define where the centre of the `Element` should appear in pixels
* `width` and `height` which define the dimensions of the `Element` in pixels
* `angle` which defines the angle at which the `Element` should appear in radians
* `arc` which defines the arc over which the `Element` will be drawn
* `xscale` and `yscale` which define the scaling for the `Element` as a ratio (eg 0.5 is half the size and 2.0 is twice the size)
* `thickness` which defines how thick (in pixels) the `Element` should be
* `sections` and `subsections` which defines how the `Element` should be divided up
* `color` which defines, as a 4-byte integer, what colour the `Element` should be

You can use the `set` command in **pivedit** to alter these properties.

In addition, all elements also have a `name` (set by the `name` command), a `string` (set by the `text` command) and a set of attributes which vary from element type to element type (set by the `attr` command).

All of these properties can be listed for an element in **pivedit** by using the `examine` command.
