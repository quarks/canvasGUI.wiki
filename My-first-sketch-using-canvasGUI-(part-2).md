# Create the sketch code
Using the sketch `My1stGUI` created earlier we will add some code so that is ready for us to create our GUI.
```
let gui;

function setup() {
  let p5canvas = createCanvas(400, 180);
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

At the moment the button has a blank face, so lets add some text and change its color scheme from the default blue to green.
```
gui.button('btn1', 50, 10, 200, 26).text('Click me!').scheme('green')
```
Lastly we need to add an eventhandler for when the button is clicked
```
gui.button('btn1', 50, 10, 200, 26).text('Click me!').scheme('green')
  .setAction((info) =>  {
    // event handling code
  });
```
The control modifier methods e.g. `text`, `scheme`, `setAction` can be chained together giving us a simple way to customize the control.

Putting it all together we can create a sketch that displays a rectangle whose color changes everytime the button is clicked.
### The final sketch
```
let r = 255, g = 200, b = 200;
let gui;

function setup() {
  let p5canvas = createCanvas(400, 180);
  // Create the GUI controller for this canvas
  gui = GUI.get(p5canvas);
  gui.button('btn1', 50, 10, 200, 26).text('Click me!').scheme('green')
    .setAction((info) => {
      r = round(random(128, 255));
      g = round(random(128, 255));
      b = round(random(128, 255));
  }
  );
}

function draw() {
  push();
  background(240);
  fill(r, g, b);
  stroke(0);
  rect(50, 50, width - 100, height - 80);
  pop();
  gui.draw();
}
```
You can view this sketch in action [here](http://www.lagers.org.uk/canvasgui/guides/button.html)