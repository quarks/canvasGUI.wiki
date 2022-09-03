# Getting started with canvasGUI in the PDE
This guide show you how to add the controlGUI library to a sketch in the PDE. It assumes that you have installed p5.js mode and that it is the selected node so that when you launch Processing it opens with 2 tabs 
1. a skeleton sketch with empty `setup` and `draw` methods
1. an index.html webpage tab

If you haven't done this then do it now.
## Adding the canvasGUI library code
1. Start Processing and immediately save the empty p5.js sketch as `My1stGUI`
1. Add a new tab and call it `gui.min.js` for the canvasGUI library code
1. Copy the library source code to this new tab
* In github click on the code button and open the source file `dist/lib/gui.min.js`
* Click on the RAW button and the library code will open in a new window as simple text.
* Select and copy the entire text with Ctrl+A then Ctrl+C (windows) or Cmd+A then Cmd+C (osx)
* paste the code into the PDE tab with Ctrl+V or Cmd+V

Your PDE should look this -

![gitwiki_pde_01](https://user-images.githubusercontent.com/1048291/188272382-25409487-d1a2-4abe-9677-eba633b6743e.png)

You should never makes code changes in the `gui.min` tab. If you accidentally alter the code simply copy and paste the library source as you did before.

 
