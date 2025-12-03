## About canvasGUI 

### canvasGUI Version 1
Back in March 2022 I decided to bite the bullet and learn JavaScript. I started by translating some of my Processing Java sketches to p5js sketches but soon decided I wanted a GUI library similar to G4P (Processing Java library) so I started to create canvasGUI.
Now in November 2025 I know a lot more about the JavaScript language and about p5js it is time to use that knowledge to improve canvasGUI.

### canvasGUI Version 2
If you have used canvasGUI 1.1.1 before you will feel right at home with V2 because the API is virtually unchanged and many sketches will run with only minor code changes if any (see below). What has changed is the engine. 

* the event handling and control rendering algorithms have been completely rewritten
* the data structures for color schemes have changed so that control backgrounds can be translucent
* enhanced functionality for many of existing controls
* some minor visual enhancements to some existing controls
* text font, size and style can be set for any control that displays text.
* draggable control panels

## API changes between V1 and V2
The most significant change is in the code to create the gui controller. V2 requires all gui controllers are 'named' so that a sketch can have multiple independent guis.

The statement
```javascript 
gui = createGUI(name, canvas)
```
follows p5js object creation conventions (e.g. createCanvas, createVector...) and is the recommended way to create a GUI controller. 

Version 1 version provided two methods for creating GUIs
```javascript
gui = GUI.get(canvas)
gui = GUI.getNamed(name, canvas)
```
they both are still present in V2 and are deprecated and should be changed to use the `gui = createGUI(name, canvas)` method.

The two methods have been removed in V2
```javascript
gui.stopEventHandling()
gui.startEventHandling()
```
and should be replaced replaced with 
```javascript
gui.disable()
gui.enable()
```
apart from that a sketch written using canvasGUI v1 will work with v2, inheriting the new benefits.

### p5js web editor and canvasGUI
The release of canvasGUI v2 is supported with a new [account dedicated to canvasGUI](https://editor.p5js.org/canvasgui/sketches) on the p5js web editor. It has many annotated sketches demonstrating most of the library controls and features.
