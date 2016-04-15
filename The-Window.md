# The Window

Not to be confused with the window that Pivionics is displaying to, a Pivionics `Window` is simply an `Element` that acts as the root container for all `Element`s to be displayed at once.

A .piv file typically represents one window, and the windows are edited using the **pivedit** program.

Each `Window` is only processed by the `Compositor` if it is the current one, meaning you can have any number of `Window`s and then switch between them using the `Compositor`.

It's worth noting that `Window` parameters won't be saved in **pivedit**, and this is because they are automatically set by the `Compositor` to match the `Renderer` settings; for example its `width`, `height`, `cx` and `cy` are automatically set to the dimensions and centre point of the `Renderer`'s screen.
