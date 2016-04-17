# Spiral

The `Spiral` element is a simple modification of the `Circle`, and as such all of the properties and attributes are the same as `Circle`.

Rather than re-listing `Circle`, please [[read this page first|Elements:-Circle]] as all of it still applies to `Spiral`.

## Using `Spiral`

A spiral is a circle with a radius which decreases as your draw around the circumference. The amount of times a `Spiral` goes around is defined by it's `arc` property - `set arc deg 360` will give you a pretty lame spiral which only goes around once, whereas `set arc deg 3600` would loop around 10 times while it spirals inward, giving a rather more pleasing spiral

## Spiral Performance

Spirals have a lot more points than their equivelant sized circles; the default of 360 sides will be visibly angular at a 3600 degree arc.

You will also notice that the points don't quite seem to meet the next when longer sides are drawn. This is because the calculation doesn't take into account how much the line has shrunk in width, and it was a conscious decision to leave this in. If you need your spiral to meet up, you can use the `dirtyfix` attribute as in `attr dirtyfix true`.

Spirals aren't all that useful, however, and I've left them in as a curiosity - they're fun to play about with.