I started to create the project with the implementation of the GTK(3) function interface.

This meant to make the GTK3 functions from the GTK GNOME project available as native Rebol or Ren-C function.

Most functions are pretty straightforward to implement.

The hard ones are the g_signal_connect_data functions. How to make a widget connection to a function callback? How to close a window?

Returning values:
void - 
integer - 
text - 
block - 
handle - 

Arguments passing to functions:
handle - 
integer - 
text - 
block - 

