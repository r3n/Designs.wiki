This is a project for the implementation of a GUI in Ren-C using the GTK(3) function interface.
There has been a gui project for the official R3, but it somehow was never implemented or at least did not make it into the official open sourced version.
Some documentation for this can be found [here](http://www.colellachiara.com/soft/Misc/r3-gui.html) and [code here](https://github.com/angerangel/r3bazaar/blob/master/builds/windows/r3-gui.r). 

Using GTK3 for creating a GUI means to make the GTK3 functions from the GTK GNOME project available as native Rebol or Ren-C functions.

Most functions are pretty straightforward to implement.

If we consider some basic methods used by the Ren-C source like:

Arguments passing to functions:
* handle - GtkWindow *window = VAL_HANDLE_POINTER(GtkWindow, ARG(window));
* integer - unsigned int border_width = rebUnboxInteger(ARG(border_width));
* text - const char * str = cast(char*, VAL_STRING_AT(ARG(str)));
* block - 
* void - Optional argument - 

Returning values:
* void - return rebVoid();
* integer - return rebInteger(result);
* text - return rebText(result);
* block - return block;
* handle - return rebHandle(screen, 0, nullptr);



The hard ones are the g_signal_connect_data functions. How to make a widget connection to a function callback? How to close a window?

