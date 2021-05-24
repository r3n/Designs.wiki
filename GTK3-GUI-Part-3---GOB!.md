The way to interact with GUI elements.

In Rebol 2 this was done using AGG constructed widgets that were structured with use of `FACE`s or facets.
These were then located at `system/view/` and in particular the view function placed the main screen at `system/view/screen-face`.
(* see source view function in part 2)

The way (Saphirion/) Atronix implemented an interface, they built one using SKIA, a graphics library to do all sort of drawing, similar to R2 solution.

R3 uses GOB! structure to keep the data for the GUI elements.

Ren-C has eliminated a lot of the code, which was not bad because it would take a lot of time before a decent GUI was to be added.



