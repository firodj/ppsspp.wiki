Frame dumps are very useful for graphics debugging. They consist of a complete log of all the graphics used in a frame, which can be loaded back into PPSSPP by another user and debugged.

There is currently only UI for creating frame dumps on Windows. This might be improved in the future.

Here's how you do it:

* Start your game, play to the place where you have a graphical problem.
* Open the log console (optional)
* Choose Debug->GE Debugger in the window menu
* Press record
* You'll see something like the following written in the log console:

        N[G3D]: Debugger\Record.cpp:386 Recording filename: C:\dev\ppsspp\Windows\..\memstick/PSP/SYSTEM/DUMP//ULESxxxxx_yyyy.ppdmp
        N[SYSTEM]: Debugger\Record.cpp:623 Recording finished

* Take this file and upload it or email it or whatever.
