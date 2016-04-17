# `Window`-contained `Element` Structure

An `Element`, simply put, is a block of "something" that will appear on the screen. There are many types of element, and they are expandable so more and more types of element can be created. 

## Drawing Elements
The easiest elements to conceptualise are going to be the ones which actually draw something to the screen, like [[Circle|Elements:-Circle]], [[Box|Elements:-Box]] or [[Text|Element:-Text]]. Each of these takes a number of parameters, like where it should appear, how big it should be, what colour it should be and so on and so forth.

## Container Elements
Each element can contain any number of any other type of element in addition to having information about itself. This allows for a second sort of element, the `Container`, which are used to group together it's contents into a single element to be dealt with.

Some containers, such as the [[Rotation|Element:-Rotation]] and the [[Rescale|Element:-Rescale]] have additional functions which alter the way it's child elements are arranged.

## Inheritance of Transformations
When you rotate, scale or translate an element, its descendants (children, children of children, etc) inherit the transformation too - this way moving a container x pixels to the left automatically moves all its constituent elements x pixels to the left too, without the need to adjust all of them individually.

Inheritance can be turned on and off individually for `scale`, `angle` and `position` on a per-element basis; most elements default to inheriting all three (it may not be sensible for some elements to do this, in which case they may default to no inheritance on one or more of the transformation types)

## Element Names
Elements can be given Names. There is no requirement for these to be unique, but I strongly recommend you do make your element names unique just as a matter of good practice (generally only the first element matching a name will be returned in a search for example). You can use the [[find|Commands:-find]] and [[move|Commands:-move]] commands with the names you set, making editing a lot quicker. Use the [[name|Commands:-name]] command to actually set the name of the current element.

