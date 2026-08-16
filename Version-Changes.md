### 3.2.0

Adds the frameset control (`CvsFrameSet` class) to enable groups of controls to be visually'framed'.

The grid layout now includes the 'frame' method to create rrames that can be added to the frameset.

Shortcut aliases 'C', 'B' and 'F' added for the 'cell', 'border' and 'frame' methods in grid layout.

'config' method has been deprecated use the 'format' method instead.

The checkbox control has a new method, `setSelected(boolen)` to simplify changing the control's state programmatically.

Fixes bug in parent method of CvsPin

------------------------------

### 3.1.1
Viewer control now automatically calculates the minimum scale to ensure the image(s) fill the entire viewer control.

When scrolling the image in the viewer the user has a choice between the standard scrollbars on the right and bottom sides and a 2D scroll-pad in the bottom right corner.

The slider control now has 2 new read-only properties, `lowLimit` and `highLimit`

------------------------------


### 3.0.0
Library refactored to remove all external dependencies. The code in 100% TypeScript / JavaScript