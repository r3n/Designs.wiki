The way to interact with GUI elements.

In Rebol 2 this was done using AGG constructed widgets that were structured with use of `FACE`s or facets.
These were then located at `system/view/` and in particular the view function placed the main screen at `system/view/screen-face`.
(* see source view function in part 2)

The way (Saphirion/) Atronix implemented an interface, is shown in [their code](https://github.com/zsx/r3/tree/atronix/src/agg). Atronix has further built on their GUI using [SKIA](https://skia.org/), a graphics library to do all sort of drawing, similar to R2 solution.

R3 uses GOB! structure to keep the data for the GUI elements.

Ren-C has eliminated a lot of the code, which was not bad because it would take a lot of time before a decent GUI was to be added. A minimal implementation has been kept though.

What we need is more than the mini GOB!, yet it has to be seen if the entire original R3 code should be brought back in. The code for that is in [original GOB! code](https://github.com/rebol/rebol/blob/master/src/include/reb-gob.h).

Now WHAT IS A GOB! ?

GOB! stands for Graphic(al) OBject, the exclamation mark says it is a Rebol type.

To keep it short, the GOB! holds the various proprieties of an element. It can be all kinds of element, a window, a button, an image and so on.

The GOB!'s are created from the information coming from the input block given to the VIEW function.

From the GOB!s the information is taken to create the interface (using GTK3).

Because the information to display can depend on the actions taken by the user, the showing of the graphic elements cannot be done from the original view-block. Doing that would mean that elements that were hidden or show or altered can reappear in their original state.

Traversing the GOB!s 

Original handling code for GOB! type can be found at [t-gob.c](https://github.com/zsx/r3/blob/atronix/src/core/t-gob.c).

And in the r3-gui.r [sourcecode](https://github.com/angerangel/r3bazaar/blob/master/builds/windows/r3-gui.r) there can be examples found on how to deal with GOB!s.





