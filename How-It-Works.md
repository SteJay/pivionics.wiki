## How It Works (Practically)

* A program (yet to be written) called **pivrend** is run as a daemon, which reads a directory full of .piv files, each of which described a screen to be displayed (such as an HSI, or an Attitude Indicator, etc).
* In addition an _interpreter deamon_ (also yet to be written) will be running which will be responsible for taking output from your flight simulator and converting it to information pivrend can use, and converting information coming from pivrend back into information for your flight simulator.
* A program called **pivedit** (which is the only one to have yet been written) is used to create and edit .piv files. The program has its own renderer and so does not require pivrend to be running. It takes command input, and while using the terminal it also creates a window on the screen to render what you are editing; for this reason you will need to be using a terminal program like xterm and be running on an X-Windows desktop system.


## How It Works (Conceptually)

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