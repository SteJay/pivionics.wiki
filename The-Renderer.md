# The Renderer

Pivionics has a `Renderer` class which encapsulates the portion of the system that does the actual drawing to the screen. The `Renderer` class itself contains empty functions and doesn't do any actual drawing as it is a base class for API-specific derived classes, and uses void pointers rather than being specific to any such implementation.

This approach allows me to retain the base code while not tying myself to a specific library (such as [https://www.libsdl.org/](SDL2)), so the actual program is using an `SdlRenderer` which fills out the empty functions
with SDL-specific ones and provides the functionality.

## Rendergons

Shut up, I like the name. The `Rendergon` is a structure designed to hold the information the renderer needs to draw one polygon of up to 4 sides or one surface. This is a bit 'clunky' in my own opinion, but it works and gets me up and running. `Rendergon`s are stored in a vector, both in the `Compositor` and the `Renderer`. Rendergons contain an array of four `Points` and a `point_count` so that the `Renderer` knows whether the points represent a single point, line, filled triangle or filled quad. They can also represent surfaces, in which case they will have two points which represent the centre point for the surface and the height and width respectively.

## Starting the Renderer

The `Renderer` will be initialised and run by the program, and will then run in its own thread, faithfully running through it's vector of `Rendergon`s over and over again, as fast as it can. Performance is highly dependent on the amount and size of the polygons being drawn, as it is dependent on the SDL2_gfx library for rasterisation.

Once the `Renderer` has been started, it will be linked with the `Compositor` which will then update the `Renderer` with its own set of `Rendergons` as and when they are changed. 

## Registering Surfaces

In addition to creating `Rendergon`s to represent component polygons of `Elements`, the `Compositor` also uses the `Renderer` to allocate surfaces (or textures) for display; this is a necessary departure from how polygons are drawn, for example the Renderer has to take on the work of rotation and scaling which should really be done by the `Compositor`.

The `Compositor` therefore registers surfaces to be used by the `Renderer` as it creates the `Rendergon`s referencing those surfaces, and while the `Compositor` can free surfaces once they are no longer needed, the responsibility of freeing up unused surfaces will ultimately rest on the `Renderer`.

## Stopping the Renderer

When stopped, the `Renderer` will go back to its initial state before initialisation; the program can then restart the `Renderer` (perhaps with different settings) or exit in a clean state. Stopping the `Renderer` should delete all cached `Rendergon`s and surfaces (textures in the SDL implementation).