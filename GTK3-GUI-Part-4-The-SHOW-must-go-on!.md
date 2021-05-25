SHOW a project.

So we already know that we need to show the graphic objects from the content of the GOB! objects.
Showing from the input view-block is not feasible, for that may not hold actual values.

But actually this part is probably the simplest part of all.

Because we pass this task to the GTK3 functions that will show the elements for us!

Only thing we might have to do is create Rebol convenience functions like SHOW, SHOW-ALL that in their turn just call gtk_widget_show() and gtk_widget_show_all().

Perhaps even add an REFRESH (that will also call a show function)

The one thing I can think of right now is for GUI elements that should be hidden, so visibility will be set to false. Because there is a gtk_widget_hide() function, care must be taken that this will work out fine.

That's it for the regular GUI design.

Next to the drawing stage.