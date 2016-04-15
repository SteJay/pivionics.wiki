# Pivionics
Pivionics is a two dimensional graphics system, aimed at producing simulated flight instrumentation and control systems. **Pivionics is a work in progress and is not yet developed even to an alpha stage!**
Pivionics is licensed under the [GNU General Public License version 3](http://www.gnu.org/licenses/gpl-3.0.en.html).

## How It Works

_Note the terminology here, where `Window`, `Renderer` and `Compositor` are different concepts to what you may expect!_

There are one or more `Window`s, each of which contain `Element`s which represent visible or conceptual elements to control and define what should be displayed. Only one `Window` will be visible at once, and will be processed by the `Compositor` which, in turn, will update the `Renderer` with what it should display.

* There are one or more `Window`s
    * A `Window` in Pivionics terminology is the base `Element` which contains one screen full of information
    * A `Window` is an `Element` but its parameters are set by the `Compositor`
* Each `Window` contains one or more `Element`s
    * An `Element` is conceptually one 'diplay unit' such as a `Circle` or a `Box`
    * `Element`s can contain other `Element`s, forming a 'tree' and allowing `Container` `Element`s
* Only one `Window` can be visible at any one time
    * The `Compositor` is linked with the currently visible `Window` and this can be changed at any time, preventing the `Compositor` from computing `Element`s which won't be displayed.
* The `Compositor` examines the currently visible `Window`
    * The `Compositor` is the bridge between the currently visible `Window` and the `Renderer`
    * The `Compositor` breaks the `Elements` contained within a `Window` down into requisite points, lines, polygons and surfaces.
* The `Renderer` continually works in the background
    * The `Compositor` updates the `Renderer` with this information when necessary
    * The `Renderer` does the actual work of displaying surfaces, points, lines and filled polygons to the screen
    * The `Renderer` runs in its own thread, repeatedly drawing frame by frame
    * Performance is affected by what is drawn, the surface area being the ultimate deciding factor