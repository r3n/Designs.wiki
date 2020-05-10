Created a new branch gtk-view

It has a basis in the branch hcchat work. I removed some code from that. And there must be some functions added.

There is a need for an UPDATE function that will update the specified GUI elements properties.

SHOW will also update the GUI elements properties and make sure the element is visible.

HIDE will hide or make visibility false

VIEW-GTK-ADD-WINDOW will add the window object to the application and set the 'title or 'text and 'modal and 'size and other possible properties.

VIEW-GTK-ADD-WIDGETS loops over the various GEs adding them in the designed way (HBox VBox or other layout) and setting all properties for its type.
The reproducing (loop) should take into account the order in which the GEs were added from within the LAYOUT block in the first place.

A function where a callback is taken care of for executing a Rebol block of code (for example on a button click). Within such a block other GEs properties can be (re)set and these can be reSHOWn. 

Let us start at the end, where everything is ready.

We need an UNVIEW that closes the window.

In the chat example we have seen that the Quit button was used to connect the clicked signal from the button to the gtk_widget_destroy on the window using the G_CALLBACK callback macro(?).

So the unview will go and do this destroy action on the window and we can also choose to end the application.
To find the window we use the top construction from the example when we needed to find an element by name.
