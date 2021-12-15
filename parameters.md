# Parameters

## Grid 

Defining a grid helps to maintain a set of boxes that fit together nicely. E.g. when printing boxes to organize your drawers you can measure your drawer and divide it, say by ten. Then to create two big boxes filling your drawer, give them a size of (5x5x10). Or do them half-height (5x5x5) and stack five smaller boxes on top of them (1x5x5).

> Note: If you prefer to work without a grid, simply set grid dimensions to 1!

### GridWidth
Defines the width (X) of a grid unit in millimeters 
### GridDepth
Defines the depth (Y) of a grid unit in millimeters 
### GridHeight
Defines the height (Z) of a grid unit in millimeters 

## Box

Settings that define the shape and dimensions of the resulting box.

### Width
Width of the box in [grid units](grid)
### Depth
Depth of the box in [grid units](grid)
### Height
Height of the box in [grid units](grid)
### WallSize
Wall thickness in millimeters
### Stacking
Size of the stacking seam in millimeters. If you don't want your boxes to be stackable, you might want to set this value to 0.0 
### BottomBy
Whether the bottom thickness is defined by wall size or stacking height. Using the latter might result in a chamfered bottom seam, but takes less printing time.
### BottomShrink
Used to shrink or enlarge the stacking seam by some amount to ensure a proper fit when stacking boxes. Depending on your printer accuracy 0.2-0.5 millimeters might fit well.
### Radius
Corner radius in millimeters
### Smoothness
Corner smoothness, i.e. number of segments that form a corner.
> Note: Set this to 0 to get a chamfered corner!

## Handle/Label
Use these options to add a grabbing handle or label area to the box
### AddHandle
Whether to add a handle or not
### HandleWidth
Width of the handle in millimeters
### HandleDepth
Depth of the handle in millimeters
### HandleHeight
Height of the handle in millimeters.
> Note: be sure to set a reasonable height to keep the resulting overhang angle printable without supports! Keeping Height=Depth generates a 45° overhang - that's a safe value for most filaments and printers!
### HandleOffset
To offset the handle further down from the top.
> Note: You might want to set this to your printing layer height to prevent any stacking issues!

## Segmentation
Options to further subdivide a box, i.e. add inner walls.
### AddSegments
Whether to add segments or not
### SegmentsWallSize
Guess!
### WidthSegments
Defines the nmumber of walls along the Width axis (X) as well as their individual height. Ok, this needs some explanation:

- A number (0-9) char defines the height of a wall: 0=off, 9=full height.
- Spacing is done by dividing the box' width by the number of walls. Example: A value of "5" creates a single wall with half height in the middle, "050" does the same. But a value of "005" will create a wall in the right 1/4 of the box.

![Alt Width Segments "5"](images/segments050.png) ![Alt Width Segments "005"](images/segments005.png)

Just play with this, you'll get the trick.

### DepthSegments
Same as with [WidthSegments](WidthSegments), but for the depth-axis (Y).
