# Pivionics
Pivionics is a two dimensional graphics system, aimed at producing simulated flight instrumentation and control systems. **Pivionics is a work in progress and is not yet developed even to an alpha stage!**
Pivionics is licensed under the [GNU General Public License version 3](http://www.gnu.org/licenses/gpl-3.0.en.html).

Pivionics is dependent on the following libraries; you will need the **development files** installed for these (so the appropriate -dev or -devel packages in your Linux distribution!):

* Standard GNU/Linux implementation of the C++ Libraries including STL
* SDL2
* SDL2_image
* SDL2_ttf
* SDL2_gfx

In addition you will need GCC for C+ (g++), X-Windows and a terminal emulator application which allows you to launch X applications from the console.

**Again, Pivionics is a work in progress. EXPECT SEGMENTATION FAULTS, CRASHES, LOCKUPS AND ALL MANNER OF NASTY THINGS. I will remove these notices once I have stabilised the code and fixed the many, many bugs so you all know it's safe to use.**

# The .piv Editor

The only program currently created (and it's full of bugs at this stage including random segmentation faults down to improper resource locking) is **pivedit**. It has its own simple help (type "help" in the console part of the editor) and relies on being run in an X-Windows environment (ie. GNU/Linux Desktop).

You should check out the pivedit Tutorial for an in depth view on how to use pivedit.
