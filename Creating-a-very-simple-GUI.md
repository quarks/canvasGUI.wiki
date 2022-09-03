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
  background(240);

  /*
    the users sketch code goes here
  */

  pop();
  gui.draw();
}
```
The four lines of code inside are essential for any sketch using canvasGUI.
