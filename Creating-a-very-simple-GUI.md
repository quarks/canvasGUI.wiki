# Create the sketch code
Using the sketch `My1stGUI` created earlier we will add some code so that is ready for us to create our GUI.
```
let gui;

function setup() {
  let p5canvas = createCanvas(600, 400);
  // Create the GUI controller for this canvas
  gui = GUI.get(p5canvas);
}

function draw() {
  push();

  // The users sketch code goes here and it must include a call to
  // 'background(...)' or overwrite the entire drawing surface 
  // otherwise visual changes to the controls UI will not be visible.

  pop();
  gui.draw();
}
```
_The three lines of code shown inside the `draw` method are required by any sketch using canvasGUI._

## Adding a button
We have created the gui controller with `gui = GUI.get(p5canvas);` now we can create a button like this
```
gui.button('btn1', 50, 10, 200, 26)
```
Other controls are created in a similar way
```
gui.<control-type>(<unique-id>, <x>, <y>, <w>, <h>)
```
Every control must have a unique identity supplied by the user. The other four parameters define the position of the control (top-left corner) its width and height.