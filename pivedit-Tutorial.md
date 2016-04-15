# The Pivionics window editor tutorial

Each `Window` (screenfull of stuff) in Pivionics is defined by a .piv file. Rather than just coding your own _pivs_ (as we'll call these files from now on) using a text editor, which is perfectly possible, it's nice to see the graphical results while you're editing.

For this purpose, I have provided an editor called `pivedit`, which does feature basic online help (via its `help` command) but I thought it would be nice to have a blow by blow tutorial of how to use it.

# Tutorial
## Launching pivedit

We're going to assume here that you've downloaded the source to /home/user/pivionics and that you're working from there, as installing pivedit system-wide is nonsensical until it is more stable and useable. Please note that I will be using code blocks below which will show the **output and input** - it is not, for instance, necessary to type `user@linux:~$ ` in the following example, that represents your command prompt. Open up your favourite xterm-alike and issue the following:

    user@linux:~$ cd /home/user/pivionics
    user@linux:~/pivionics$ make bin/pivedit && bin/pivedit

This will make pivedit (if it has not already) and then run it. The program will open a new graphical window, pause for a few seconds and then give you the following in your terminal window (which you should switch back to as the graphical window will now probably have focus):

    Pivionics Window Editor  Copyright (C) 2016  Stephen J Sullivan
    This program is licensed under the GNU General Public License version 3.
    This program comes with ABSOLUTELY NO WARRANTY; without even the implied
    warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE .
    This is free software, and you are welcome to redistribute it under certain
    conditions. You should have received a full copy of the license along with
    Pivionics, in a file called "LICENSE" and/or "COPYING", and running this
    program with --license will also produce a full copy of it to the shell.
    Type "help" for a list of available commands.
    
    />

You may now type commands in. As the little welcome message says, we can type "help" to find out what commands are available:

    /> help
    Commands available:
    Listing:       child children examine ex parents siblings sibl types
    Navigation:    cd cu enter exit find
    Elemental:     add delete new remove
    Manipulation:  decap decapsulate encap encapsulate name rename set
    Miscellaneous:  load save quit
    Type "help <command>" for more information (where <command> is one of the
    keywords above).
    
    />

To quit we simply type "quit".

    /> quit
    user@linux:~/pivionics$ 

Once we've used `make` we don't need it again, so we'll just use `bin/pivedit` from now on.

## Loading the example files

Pivionics comes with a _piv_ directory containing a few examples and tests; this is where I'm storing the .piv files I'm working on. You can load these right from the commandline; simply specify the path and filename of the .piv you'd like to edit after `bin/pivedit` on the commandline:

    user@linux:~/pivionics$ bin/pivedit piv/test.piv

## Exploring the example files in the editor

Use the command in the above section (`bin/pivedit piv/test.piv`) to load the test file in the editor. This will display a 4x4 grid (a `Box` with four `sections` and four `subsections`) next to a `Circle` with three `Spiral`s in it.

You can see the `/>` prompt - similar to the way your shell prompt shows you what directory you're currently editing, this shows you that you are currently editing the `Window` element itself. We can list the properties of this `Window` by using the `examine` command, which will show me various things that have been set by the `Compositor`, but we're more interested in the things within this `Window`. To list them, we would use the `children` command:

    /> children
    Children of current element in "tuid:Type(Name)" format:
    0:Box()
    1:Circle()
    2:Spiral()
    3:Spiral()
    4:Spiral()
    
    /> 

This shows us that the _current element_ (the `Window`) contains five elements. Each one is prefixed with a number, the tuid, which we will come to in a minute, and contains the element's name (unset in this example) in parentheses.

Lets change the Box so that it displays a bunch of triangles instead of a grid of lines. In order to edit the Box, we have to `enter` it (similar to how you have to use the `cd` command in a shell to edit a subdirectory of the current one). The `enter` command can be used to change the _current element_ to either a `sibling` or a `child` - in order to prevent an unfortunate syntax I will use `enter`'s synonym, `cd`:

    /> cd child 0
    Current element changed to child:0
    
    (Default Window)/Box/> 

Notice that `(Default Window)` appears as an extra clue you're editing a child element. You can also see that you are editing a `Box`. If we `name` the `Box`, however, the prompt will show the `name` rather than the type of element:

    (Default Window)/Box/> name MyBox
    (Default Window)/(MyBox)/> 

To avoid confusions, names in this "path" on the prompt are always surrounded by (parentheses).

Now we'll change the `drawmode` to triangles to achieve our goal:

    (Default Window)/(MyBox)/> attr drawmode triangle
    (Default Window)/(MyBox)/> 

Striking, no? What we did there was set the `drawmode` attribute of the box to `triangle` - you can see the wiki page on the `Box` element for more information. You can set whatever attributes you like on any element, although only certain ones will elicit any sort of visible response. These are specific to each type of `Element` though; what you will be changing most of the time (aside from attributes and names) are the properties available for all elements. Before we come onto setting them, let's see how we can list all the parameters for our _current element_, the `examine` command:

    (Default Window)/(MyBox)/> examine
    Current Element is Box named (MyBox)
    cx: -200, cy: 0, width: 380, height: 380, xscale: 1, yscale: 1
    angle: 0, arc: 6.28319, thickness: 1, sections: 4, subsections: 4, color: ffffffff
    Inherit Position: true, Inherit Angle: true, Inherit Scale: true
    Attributes:
    Attribute: drawmode = "triangle"
    
    (Default Window)/(MyBox)/> 

Lets leave the `Box` alone, and edit the `Circle` instead. We could use the `exit` (aka `cu`) command to change the _current element_ back to the `Window`, but as I mentioned earlier `enter` or `cd` can also be used for siblings, so lets use the `siblings` command (similar to how we used the `children` command earlier) to see what tuid numbers we can jump to, and then use `cd` to jump to the `Circle`:

    (Default Window)/(MyBox)/> siblings
    Siblings of current element in "tuid:Type(Name)" format:
    0:Box(MyBox)
    1:Circle()
    2:Spiral()
    3:Spiral()
    4:Spiral()
    
    (Default Window)/(MyBox)/> cd sibling 1
    Current element changed to sibling:1
    
    (Default Window)/Circle/> 

## Altering the properties of the current element

Now we'll change the colour of the `Circle` and make it filled:

    (Default Window)/Circle/> set color 0xff0000ff
    (Default Window)/Circle/> attr drawmode filled
    (Default Window)/Circle/> 

Here we made it red. Note the C++-like `0x` hexadecimal notation. In this case we have specified red. If you are confused by this, have a look at the hexadecimal notation used in html - the extra two represent the `alpha`, and I recommend that you keep this at `0xff` as using the alpha _does work_ but you will get ugly  and not always predictable lines where two sections of an Element meet.

We can set any of the properties listed by `examine` between the "Current Element is" line and the "Attributes:" using the `set` command. For convenience you can also specify which property you want to change first and use the = sign, as long as there are space either size of the =:

    (Default Window)/Circle/> color = 0x4000ff
    (Default Window)/Circle/> 

## Removing and Adding elements

Now the `Circle` is dark green. Note that I was able to miss off the two most significant digits as they were 0. This gives us the tools we need to change stuff that's already there, but even more useful is the ability to add and remove things! To do this, you use the `add` and `remove` (or `new` and `delete` commands); as we already have things in our editor let's do delete first - lets get rid of those spirals. First we need to switch to the first one, so let's use `siblings` to find out its number and `cd sibling` to switch the _current element_ to it:

    (Default Window)/Circle/> siblings
    Siblings of current element in "tuid:Type(Name)" format:
    0:Box(MyBox)
    1:Circle()
    2:Spiral()
    3:Spiral()
    4:Spiral()
    
    (Default Window)/Circle/> cd sibling 2
    Current element changed to sibling:2

Now we can actually delete it, noticing how the _current element_ is automatically set to the parent, the `Window`, but does not return the prompt to the `/>` that we're used to. We are editing the `Window` as an element; we need to be aware of this when we come to save our work (I will explain more later):    

    (Default Window)/Spiral/> delete
    (Default Window)/> children
    Children of current element in "tuid:Type(Name)" format:
    0:Box(MyBox)
    1:Circle()
    2:Spiral()
    3:Spiral()
    
    (Default Window)/> 

You should also have noticed that the Spiral is gone, and the tuid of the other spirals have changed, as shown by `children`, so in order to delete the next spiral, we need to switch to the second child:

    (Default Window)/> cd c 2
    Current element changed to c:2
    
    (Default Window)/Spiral/> delete
    (Default Window)/> children
    Children of current element in "tuid:Type(Name)" format:
    0:Box(MyBox)
    1:Circle()
    2:Spiral()
    
    (Default Window)/> 

And as we can see from the subsequent output of `children`, we need to issue the identical commands to delete the next one too:

    (Default Window)/> children
    Children of current element in "tuid:Type(Name)" format:
    0:Box(MyBox)
    1:Circle()
    2:Spiral()
    
    (Default Window)/> cd c 2
    Current element changed to c:2
    
    (Default Window)/> 

And there we are, no more spirals. Lets see what different kinds of things we can add before we do add something, using the `types` command:

    (Default Window)/> types
    Available Element Classes (types):
    
    Text Spiral Rotation Rescale Container Circle Box 
    
    (Default Window)/> 

We can see here that we can create a variety of different types of Element; you should note that they all begin with capital letters and this must be used in our command. Lets add another `Circle` drawing a white border around the green circle we already have. First we create the `Circle`:

    (Default Window)/> add Circle
    (Default Window)/> 

Then we switch to editing it and set its `width` to 380 and it's `cx` to 200, matching the width we saw in the green circle earlier from the `examine` command. We should really use `children` to find the appropriate tuid but I'm going to be lazy and just assume it's 2 (because we deleted all the elements at position 2 a minute ago so it'll be the next available tuid):

    (Default Window)/> cd c 2
    (Default Window)/Circle/> width = 380
    (Default Window)/Circle/> set cx 200
    (Default Window)/Circle/> 

There we go, outlined. All the other settings we require are the defaults for our new `Circle`; it's white and its `drawmode` is `outline`.

## Quickly specifying a new item with parameters

Before we use the curly brackets, you should note that **you should open and close curly brackets when using them in editor commands** (which is not the case for .piv files that you load). This is because the simple commandline interface expects commands line by line and won't remember what element you were editing in the previous line.

Curly brackets are used immediately after an `add` or `new` command in order to encapsulate property settings for that element. First we will type `exit` to return to the top level, then we will add a new circle in the middle of the others, a bit smaller, filled, and with the name of "MyCircle":

    (Default Window)/Circle/> exit
    
    /> new Circle { cx = 200 width = 150 height = 100 attr drawmode filled name MyCircle }
    />

## The frame rate and how to improve it

Please exclude the low frame rate - you'll probably notice the screen jitter when it updates. The `Renderer` counts its frame rate over each second (roughly - it isn't 100% accurate), and you can view the average rate at which the `Renderer` is drawing each frame using the `fps` command (obviously your frame rate may be different):

        /> fps
    ....................
    Approximate Frame Rate: 5 fps.
    
    />

This is the average frame rate, with the frame rate recorded for averaging when each `.` appears. That's apalling performance! The reason for this is the way the drawing routines are working, most specifically with regard to the circles.

The default number of `sections` for a `Circle` is 100; this means that each of those two filled circles is drawing 100 separate triangles, each of which overlaps slightly with the next. The drawing routines also rely on the SDL2_gfx library for rasterisation, and predictably the larger the area of a given polygon the longer it takes to rasterise and draw it.

We can improve the frame rate a lot simply by using less sections in our circles:

    /> children
    Children of current element in "tuid:Type(Name)" format:
    0:Box(MyBox)
    1:Circle()
    2:Circle()
    3:Circle(MyCircle)
    
    /> cd c 1
    Current element changed to c:1
    
    (Default Window)/Circle/> sections = 36
    (Default Window)/Circle/> cd s 2
    Current element changed to s:2
    
    (Default Window)/Circle/> sections = 36
    (Default Window)/Circle/> cd s 3    
    Current element changed to s:3
    
    (Default Window)/(MyCircle)/> sections = 36
    (Default Window)/(MyCircle)/> fps
    ....................
    Approximate Frame Rate: 36 fps.
    
    (Default Window)/(MyCircle)/> 

Better, and you can't really notice the change all that much visually, but still a much lower framerate than we'd like. The green circle is being drawn over by the new solid white one - perhaps if we change it to a torus and decrease the thickness so there's less to draw?

    (Default Window)/(MyCircle)/> cd s 1
    Current element changed to s:1
    
    (Default Window)/Circle/> attr drawmode torus
    (Default Window)/Circle/> thickness = 100
    (Default Window)/Circle/> fps
    ....................
    Approximate Frame Rate: 49 fps.
    
    (Default Window)/Circle/> 

Better still, but not ideal considering we're only drawing 88 triangles and 36 lines! I'm sure I will improve performance as I develop and improve Pivionics in general, but it's worth keeping these performance limitations in mind as even if and when I do improve drawing performance these limitation will still apply if only at a less drastic rate. Drawing lines is unilaterally faster than drawing filled polygons, which is also worth considering:

    (Default Window)/Circle/> cd s 3
    Current element changed to s:3
    
    (Default Window)/(MyCircle)/> thickness = 50
    (Default Window)/(MyCircle)/> attr drawmode outlinetriangle
    (Default Window)/(MyCircle)/> fps
    ....................
    Approximate Frame Rate: 70 fps.
    
    (Default Window)/(MyCircle)/> attr drawmode outline
    (Default Window)/(MyCircle)/> fps
    ....................
    Approximate Frame Rate: 68 fps.
    
    (Default Window)/(MyCircle)/> 
 
Interesting that it's quicker to draw triangles than an outline? This is largely due to the inaccuracy of the frame rate measurements; you should expect a variation of 2 or 3 frames per second; there is little difference in the speed of drawing 36 lines and drawing 108 and such difference is too small to measure; we'll show by changing the box and the green circle to use line-drawing modes:

    (Default Window)/(MyCircle)/> cd s 0
    Current element changed to s:0
    
    (Default Window)/(MyBox)/> attr drawmode hourglass
    (Default Window)/(MyBox)/> cd s 1
    Current element changed to s:1
    
    (Default Window)/Circle/> attr drawmode radius
    (Default Window)/Circle/> fps
    ....................
    Approximate Frame Rate: 1019 fps.
    
    (Default Window)/Circle/> 

Much better (in fact too good; I haven't yet added a proper frame rate cap which will improve general system performance while Pivionics is running)! This is unfortunate; I will be doing everything I can to improve this performance with time!

## Specifying a circle size with two dimensions

You may have noticed that in our latest addition we specified both a height and width. As a quick note, as we've named this element already we can use the `find` command to jump right to it, no matter what our current element is:

    (Default Window)/Circle/> find MyCircle
    Current element changed by find/search
    
    (Default Window)/(MyCircle)/> examine
    Current Element is Circle named (MyCircle)
    cx: 200, cy: 0, width: 150, height: 100, xscale: 1, yscale: 1
    angle: 0, arc: 6.28319, thickness: 50sections: 36, subsections: 1, color: ffffffff
    Inherit Position: true, Inherit Angle: true, Inherit Scale: trueAttributes:
    Attribute: dirtyfix = "", Attribute: drawmode = "outline"
    
    (Default Window)/(MyCircle)/> 

So what will the radius of our circle be, 150 or 100? Actually it's neither! In order to demonstrate what's happening here, we'll add a `Box` of the same dimensions using the `crisscross` `drawmode`:

    /> new Box { cx = 200 width = 150 height = 100 attr drawmode crisscross }
    /> cd c 4
    Current element changed to c:4
    
    (Default Window)/Box/> 
    
As you can see, the Circle is set such as it encircles a box of the specified dimensions; the diameter of the `Circle` is therefore equal to the _diagonal_ of this box.

## Saving your work

When you come to save, you need to make sure that the _current element_ is the `Window` (the top level); if your prompt contains `(Default Window)` you should type `exit` until it doesn't (as I alluded to earlier when `(Default Window)` appeared even though we were editing the `Window`). In this case we're only 'one level in' so one `exit` will suffice:

    (Default Window)/Box/> exit
    Exited to parent element.
    
    /> 

Now we use the `save` command, to which we **must** provide a filename:

    /> save piv/tutorial1.piv
    /> 

## Encapsulation and decapsulation of elements in containers

So far we've dealt with all our elements individually, such as setting `cx` to 200 for the elements we've created. Sometimes, however, it's usefuyl to treat many elements as a single thing. This is what `Container`, `Rotation` and `Rescale` element types are for. We could create a new `Container` in which to add elements for example; we would simple use `cd` to switch to the container and then `add` to add our elements to it.

In this case, however, we already have our elements and we want to `encapsulate` them within a container, for which we use the `encap` (or `encapsulate` if you really like typing) command. This takes everything within the current element and puts them in a new element, and is exactly like using the `add` command in that we need to specify what type of element to use:

    /> encap Container
    /> children
    Children of current element in "tuid:Type(Name)" format:
    0:Container()
    
    /> cd c 0
    Current element changed to c:0
    
    (Default Window)/Container/> children
    Children of current element in "tuid:Type(Name)" format:
    0:Box(MyBox)
    1:Circle()
    2:Circle()
    3:Circle(MyCircle)
    4:Box()

While we're editing the container, lets change the angle to 15 degrees (note the `deg` keyword before the value; the angle is stored and displayed in radians):

(Default Window)/Container/> set angle deg 15
(Default Window)/Container/> 

This may not have quite been what you expected; everything did change to an angle of 15 degrees, but only relative to their own individual centres and not the centre of the `Container` itself. This is quite intentional because sometimes this is what you want to happen. If you did want the whole contents to rotate around the container's centre, you will want to use a `Rotation` element instead. The opposite of the `encap` command is the `decap` command; the following will return us to a state where everything is at `Window` level again:

    (Default Window)/Container/> decap
    (Default Window)/Container/> delete
    (Default Window)/> children
    Children of current element in "tuid:Type(Name)" format:
    0:Box(MyBox)
    1:Circle()
    2:Circle()
    3:Circle(MyCircle)
    4:Box()
    
    (Default Window)/> 

Now we'll try doing the same thing again but using a `Rotation`:

    (Default Window)/> encap Rotation
    (Default Window)/> cd c 0
    Current element changed to c:0
    
    (Default Window)/Rotation/> set angle deg 15
    (Default Window)/Rotation/> 

Oh! Exactly the same thing has happened... Again, this is intentional. The `Rotation` in this case is passing on its own angle to each of its children - we'll set the angle back to zero and then encapsulate our `Rotation` inside a `Container`:

    (Default Window)/Rotation/> exit
    Exited to parent element.
    
    /> encap Container
    /> cd c 0
    Current element changed to c:0
    
    (Default Window)/Container/> set angle deg 15
    (Default Window)/Container/> 

Notice how the `Rotation` takes its parent's angle and translates all its children accordingly, as opposed to simply passing on its own angle. This is how you use Rotations; as an intermediary container speficying that rotation should be done for all of its children relative to the centre of the `Rotation` rather than each element individually.

I won't show an example, but similarly `Rescale` will reposition all of its children according to its parent's scale in the same way, whereas a Container or Rotation will simply rescale each child without repositioning them.

## Deleting more than one element at once

If you use the `delete` command, it also deletes any children of the current element (and you therefore should **use the delete command with caution**). Lets delete our `Container` which will now delete everything:

    (Default Window)/Container/> delete
    Deleting 0x23b5d00
    Deleting 0x23ba5c0
    Deleting 0x23ae7d0
    Deleting 0x2419ad0
    Deleting 0x23fa6e0
    Deleting 0x24d5370
    (Default Window)/> 

Note that the number after `Deleting 0x` is the address of the element in memory just before it is deleted, and is included only for debugging purposes (and will be removed at some point). In this case it does go to show how the Container, Rotation, three Circles and a Box are deleted, hence six addresses are listed. Yes, the addresses will be different on your system, and in fact will probably be different if I ran through this again.

