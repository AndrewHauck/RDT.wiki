# Intro
This file is the one that determines the look and feel of the UI, as well as the actual layout of the land. Most of the raw code, and this version of this wiki page, was written by Thomas Francois [KXØSTL] (ver. Feb 12, 2020)
# [PySimpleGUI](https://pysimplegui.readthedocs.io/en/latest/cookbook/) Layout Formatting
The way PySimpleGUI handles UI layouts, is by aligning items to a grid. These are usually handled by defining UI elements in a nested...list? array? I'm not a native python speaker so I don't know the right name. Most of the items in this file are arranged like this:
> `[[Row 1 Item 1, Row 1 Item 2,],`

> `[Row 2 Item 1, Row 2 Item 2, Row 2 Item 3,]`

> `[Row 3 Item 1,]]`

Usually this coding layout gets uncomfortably wide on a screen so some new lines are added for easy viewing, but the idea is still the same underneath: it's a list of lists!
# How PySimpleGUI Elements Work
The best way to really understand PySimpleGUI would be to read the cookbook. It's a monster, but the data is all there. Most items to be placed on a UI include the many of the following common parameters:
* Value: This is the "string" that stands alone in these definitions, usually used as text on a button, text box, or menu item
* Size: Tuple of two values to override the auto sizing that PySimpleGUI does for items.
* Key: This is the "name" of the UI element. When referring to a UI element, use the line "window.FindElement("NAME_OF_ITEM")." In the main loop of the program, the variable "event" will contain the key of the element that was triggered. Just search for the keyword in the event variable to cause something to happen.
> It's handy to give similar items the same base name, and append a number to the end for referencing/updating within a loop. For example, the stage buttons are given the key "STAGE" + str(#). To check for a certain button, search for the string "STAGE" and start working from there.
# Common PySimpleGUI Elements
Here are some of the most common UI elements, and the main ones you'll want to become familiar with:
* Button: It's a button, what more do you need to know?
* Text: Text box
* Combo: Dropdown menu, expects values as a list
* Graph: Box that you can place and interact with images, shapes, lines, circles, etc.
* In: Special type of button that works with a FolderBrowser or FileBrowser
* FolderBrowser/FileBrowser: You guessed it!
* Color: There are a few different types of these, but it's where you define the color of the element.
> Note: At the top of the file is the line "sg.change.look_and_feel('DarkAmber') or whatever. This is a handy little line which sets all the default colors and fonts and things of the UI, which saves you the hassle of having to define the look of every UI element by hand. Look in the PySimpleGUI cookbook about the defaults and how to make your own!
# Layout of Elements
At the end of this file is the creation of an object called "layout." This is where you tell PySimpleGUI what order each UI element should go in. You can type out every element raw here, but it get's rather cluttered very quickly. I prefer to use variables to segment different like-items together before this stage.
# Valves
This is where the data about each valve shown on the UI is stored. The data is stored in a nifty python thing called a "dictionary." It's quite a handy feature! This section basically provides you with a way to assemble all the information about the valves that you could want into one place. Some of the information included here are:
* File paths of valve icons: These are for use on the graph element, known as the "Diagram"
* X/Y position: The location of each valve item on the graph ("Diagram"). I opened up the diagram image file in MS paint to find these values very quickly.
* State: Each valve (0-6) as True (Open) or False (Closed)
* Graph element ID: The ID if each valve is stored here 
> When an image is created in a Graph element (every UI element type really), it gets assigned an integer which can be used to reference that image on the graph. When an image on a graph gets replaced or deleted, the ID numbers change/increase and should not be expected to remain constant. An example to ponder: `      for x in range(0, 6): window.Element("DIAGRAM").delete_figure(valves["ID"][x])`