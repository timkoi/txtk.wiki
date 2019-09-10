# txCreateWindow _width_ _height_
Creates a new canvas with width _width_ and height _height_ and returns the Tk path to the canvas. You should keep the returned value if you plan to have more than one canvas and/or window.

# txDC
Returns the Tk path to the last window/canvas.

# txWindow
Alias for ``txDC``, kept for smooth migration from TXLib to TXTk only.

# txGetExtent _path_
Returns a list of two elements - the first element in the list is the width of canvas _path_, the second one is the height of it.

```
source txtk.tcl

set size [txGetExtent [txCreateWindow 800 600]]
puts [lindex $size 0] ;# should output 800
puts [lindex $size 1] ;# should output 600
```

# txGetExtentX _path_
Returns just the width of canvas _path_.

# txGetExtentY _path_
Returns just the height of canvas _path_.

# txVersion
Returns the string containing the name and the version of the currently used TXTk release.

# txVersionNumber
Returns the version number converted to a three-digit number.

# txUpdateWindow _value_
If _value_ is set to 0, then all the canvases won't be refreshed until ``txEnd`` or ``txUpdateWindow 1`` is called. If _value_ is set to 1, then the automatic window updates will be restored.

# RGB _r_ _g_ _b_
Produces a Tk color from its RGB counterpart. Returns a list that should be later passed as an argument to ``txSetColor`` or ``txSetFillColor``.

# txSetColor _?clr?_ _?thickness?_
If _clr_ is specified, sets the border pen color to _clr_, otherwise, sets the border pen color to white. If _thickness_ is specified, sets the border pen thickness to _thickness_, otherwise, sets it to 1.

# txGetColor
Returns the current border pen color.

# txSetFillColor _?clr?_
Sets the fill pen color to _clr_ if it is specified, otherwise, sets the fill pen color to white.

# txGetFillColor
Returns the current fill pen color.

# txClear _?canvas?_
Clears the current canvas or, if _canvas_ is specified, the specified canvas.

# txLine _x0_ _y0_ _x1_ _y1_ _?where?_
Draws a line that starts in {_x0_, _y0_} and ends in {_x1_, _y1_} on the canvas _where_ (if _where_ is not specified, the line is drawn on the current canvas). 

# txRectangle _x0_ _y0_ _x1_ _y1_ _?where?_
Draws a rectangle the top left corner of which is located in {_x0_, _y0_} and the bottom right corner of which is located in {_x1_, _y1_} on the canvas _where_ (if _where_ is not specified, the rectangle is drawn on the current canvas).

The rectangle will be filled with the fill pen and its border will be drawn using the border pen.

# txPolygon _points_ _?where?_
Draws a polygon with points specified in the list _points_ on the canvas _where_ (if _where_ is not specified, the polygon is drawn on the current canvas).

Example:
```
source txtk.tcl

txCreateWindow 800 600
txSetColor [RGB 0 255 255]
txPolygon {10 10 20 20 5 10 0 5} ;#draws a polygon with points {10, 10}, {20, 20}, {5, 10} and {0, 5}
```

# txSetPixel _x_ _y_ _?color?_ _?where?_
Draws a point in {_x_, _y_} that is colored in _color_ (if _color_ is not specified, the value _txGetColor_ returns is used as the color) on the canvas _where_ or on the current canvas if _where_ is not specified.
