Follow my reasoning please.

In the hcchat branch of r3n we have seen some basic GUI handling: 

A field filled with an url by the user then a push on a button reads that page and places the captured text into a textarea.

The handling mostly was done in C with the GTK function calls. There was a bit of magic with the rebSpell function (a variant of the rebElide function) that could run some Rebol code inside the C code.

Now when the layout function creates a structure in system/view/face this structure should be processed and translated to GTK function calls. I think this will be a C language exercition. 

Now when the window and its elements are displayed upon the screen and the user can interact with the GUI, say we have a button that can be clicked: 

    button1: button "Click me!" [do something using this block packed with Rebol code]

We see clearly that clicking the button should result in processing the block. Okay that could be done using some rebElide function variant. Now what if this code should change some other GUI element facet? 

Say we have a label as well:

    label1: label "Original label"

Say we have a checkbox as well:

    check1: check "Yes or No" [Does this need a block to execute when the value changes? How was this?]
    ; not important for now, let's continue

Now we will change the label when the button is pushed and depending on the checkbox we choose one value over the other:

    button1: button "CLick Me! And change that strange label over there!" [
         label1/text: either check1/value ["Positive energy!"]["Dark matter!"]
    ]

Here we see that the Rebol code can reference the other elements.

Now how will this refer to the created view structure? And how are the changes to be reflected to the GUI? 
Certainly the layout function does not recreate the whole interface again from the now changed(?) input layout block! No, but also in R2 if you wanted to see the changes put to effect, you had to call the function 'show.

So there is to be some magic to make 'show update the GTK for the window or GUI element(s).