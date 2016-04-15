# The Compositor

The `Compositor` is responsible for recursively examining a `Window` and its contents, and from that producing a vector of `Rendergon`s for the `Renderer` to display. The `Compositor`, therefore, can be considered the 'behind the scenes workhorse' of the Pivionics system, although much of the work is also done by the `Element`s themselves.

## Linking a Window

The `Compositor` needs to be linked with a `Window` which contains all of the `Element`s to be displayed. This `Window` can be changed, allowing the `Compositor` to 'switch from screen to screen' without the need to constantly update objects which are not being displayed.

## Linking a Renderer

The `Compositor` also needs to be linked with a `Renderer` which does the actual job of displaying to the screen.
This is typically done just after being linked to the default `Window` for the program.

The `Renderer` being linked should already have been started (in its own thread) and the `Compositor` acts as the bridge between the `Renderer`, the `Window` and the `Element`s within.