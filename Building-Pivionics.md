# Building Pivionics

I have not yet made any official releases, as Pivionics is far from being in a state where it can actually do what it is designed to (ie interpret data from your flight simulator).

Editor features, however, are coming along nicely and it is now possible to build a variety of gauges, albeit without the ability to link them to data. If you'd like to have a go at using _pivedit_ and see what all the fuss on this wiki is about then you're welcome to, please read on:

## Prerequisites

So far I have only tested the code on an Intel machine; it is designed to be run on Linux-based operating systems, although I'm guessing it will work on BSD and similar un*x-alikes. I have no plans to port this to Windows.

## Requirements

You will want to install `git`; this will allow you to download and update the ever-changing source code.

You need to have g++ (gcc for C++) installed (with the developer packages if you're using a binary distribution). You will also need to install the dependencies mentioned below.

To use pivedit, you will need to be running in an X-Windows environment and have a terminal emulator (such as x-term, konsole, etc) as this will be where you type your commands.

## Dependencies

Pivionics is dependent on the following libraries; you will need the **development files** installed for these (so the appropriate -dev or -devel packages in your Linux distribution!):

* Standard GNU/Linux implementation of the C++ Libraries including STL
* Standard Linux Headers & development packages
* SDL2
* SDL2_image
* SDL2_ttf
* SDL2_gfx

## Fetching

To fetch Pivionics, open a shell and navigate to where you would like Pivionics to be put. Then issue the following command:

    user@linux:~$ git clone https://github.com/SteJay/pivionics.git
    Cloning into 'pivionics'...
    remote: Counting objects: 561, done.
    remote: Compressing objects: 100% (262/262), done.
    remote: Total 561 (delta 364), reused 477 (delta 288), pack-reused 0
    Receiving objects: 100% (561/561), 2.03 MiB | 1.32 MiB/s, done.
    Resolving deltas: 100% (364/364), done.
    Checking connectivity... done.
    
This will create a directory called _pivionics_; we want to `cd` into that directory and run the `make` command:

    user@linux:~$ cd pivionics
    user@linux:~/pivionics> make
    g++ -g -o0 -std=c++11 -fdiagnostics-color=always -L./lib -DREVERSE_COLOR_ORDER -c src/stringsplit.cpp -o obj/stringsplit.o
    g++ -g -o0 -std=c++11 -fdiagnostics-color=always -L./lib -DREVERSE_COLOR_ORDER -c src/container.cpp -o obj/container.o
    g++ -g -o0 -std=c++11 -fdiagnostics-color=always -L./lib -DREVERSE_COLOR_ORDER -c src/circle.cpp -o obj/circle.o
    g++ -g -o0 -std=c++11 -fdiagnostics-color=always -L./lib -DREVERSE_COLOR_ORDER -c src/box.cpp -o obj/box.o
    g++ -g -o0 -std=c++11 -fdiagnostics-color=always -L./lib -DREVERSE_COLOR_ORDER -c src/compositor.cpp -o obj/compositor.o
    g++ -g -o0 -std=c++11 -fdiagnostics-color=always -L./lib -DREVERSE_COLOR_ORDER -c src/renderer.cpp -o obj/renderer.o
    g++ -g -o0 -std=c++11 -fdiagnostics-color=always -L./lib -DREVERSE_COLOR_ORDER -c src/sdlcompositor.cpp -lSDL2 -lSDL2_gfx -lSDL2_ttf -lSDL2_image -o obj/sdlcompositor.o
    g++ -g -o0 -std=c++11 -fdiagnostics-color=always -L./lib -DREVERSE_COLOR_ORDER -c src/sdlrenderer.cpp -lSDL2 -lSDL2_gfx -lSDL2_ttf -lSDL2_image -o obj/sdlrenderer.o
    g++ -g -o0 -std=c++11 -fdiagnostics-color=always -L./lib -DREVERSE_COLOR_ORDER -c src/text.cpp -lSDL2 -lSDL2_gfx -lSDL2_ttf -lSDL2_image -o obj/text.o
    g++ -g -o0 -std=c++11 -fdiagnostics-color=always -L./lib -DREVERSE_COLOR_ORDER -c src/window.cpp -o obj/window.o
    g++ -g -o0 -std=c++11 -fdiagnostics-color=always -L./lib -DREVERSE_COLOR_ORDER -c src/element.cpp -o obj/element.o
    g++ -g -o0 -std=c++11 -fdiagnostics-color=always -L./lib -DREVERSE_COLOR_ORDER -c src/irregular.cpp -o obj/irregular.o
    ar rcs lib/libcore.a obj/stringsplit.o obj/container.o obj/circle.o obj/box.o obj/compositor.o obj/renderer.o obj/sdlcompositor.o obj/sdlrenderer.o obj/text.o obj/window.o obj/element.o obj/irregular.o
    g++ -g -o0 -std=c++11 -fdiagnostics-color=always -L./lib -DREVERSE_COLOR_ORDER src/editor.cpp -lSDL2 -lSDL2_gfx -lSDL2_ttf -lSDL2_image -lcore -pthread -o bin/pivedit
    user@linux:~/pivionics$

As long as there were no nasty errors, you're good to go! Celebrate by loading the test file:

    user@linux:~/pivionics$ bin/pivedit piv/test/piv



    