# Welcome to The Box!
Oh my, another box generator...

Yeah, I rolled my own for some good reasons:

I tried a lot of generator scripts that create boxes. Stackable ones, with or without labels, with or without inner walls, with or without feature xyz. But I didn't found **the** ultimate script that produces the boxes I want.

Browsing all those scripts I were impressed what OpenSCAD can do and I wanted to learn coding it. And you learn the most if you create something from scratch.

And finally, the impressive [Belfry OpenSCAD library](https://github.com/revarbat/BOSL2) that makes it easy and fun to create complex geometry with few lines of code. For every problem that arose I found a function to solve it. What a masterpiece!

## Installation
Follow these steps to use The Box:

  - Install [OpenSCAD](https://openscad.org/downloads.html), if you don't have already
  - Install the [Belfry OpenSCAD library v2] (https://github.com/revarbat/BOSL2#installation)
  - Download TheBox.scad and open it

## Usage
If you're new to OpenSCAD, here is a very brief description of what to do:

  - Once you've opened TheBox.scad be sure to have the customizer opened as well (Window->Customizer in the menu)
  - Customize parameters! If AutoPreview is enabled (default) you'll see the results when the cursor exits an edit field. Otherwise press _F5_ to refresh the preview!
  - Once you're satisfied press _F6_ to finish rendering
  - Press _F7_ to save the results as a STL file
  - Print it with your favorite slicing software
  - Enjoy the box!
## [Parameters](parameters)
* [Grid options](parameters#grid)
  * [GridWidth](parameters#gridwidth)
  * [GridDepth](parameters#griddepth)
  * [GridHeight](parameters#gridheight)
* [Box](parameters#box)
  * [Width](parameters#width)
  * [Depth](parameters#depth)
  * [Height](parameters#height)
  * [WallSize](parameters#wallsize)
  * [Stacking](parameters#stacking)
  * [BottomBy](parameters#bottomby)
  * [BottomShrink](parameters#bottomshrink)
  * [Radius](parameters#radius)
  * [Smoothness](parameters#smoothness)
* [Handle](parameters#handle)
  * [AddHandle](parameters#addhandle)
  * [HandleWidth](parameters#handlewidth)
  * [HandleDepth](parameters#handledepth)
  * [HandleHeight](parameters#handleheight)
  * [HandleOffset](parameters#handleoffset)
* [Segmentation](parameters#segmentation)
  * [AddSegments](parameters#addsegments)
  * [SegmentsWallSize](parameters#segmentswallsize)
  * [WidthSegments](parameters#widthsegments)
  * [DepthSegments](parameters#depthsegments)

