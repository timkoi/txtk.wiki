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

# txEllipse _x0_ _y0_ _x1_ _y1_ _?where?_
Draws an oval that starts in {_x0_, _y0_} and ends in {_x1_, _y1_} on the canvas _where_ (if _where_ is not specified, the oval is drawn on the current canvas).

The oval will be filled with the fill pen and its border will be drawn using the border pen.

# txCircle _xc_ _yc_ _radius_ _?where?_
Alias for ``txEllipse [expr {$xc - $radius}] [expr {$yc - $radius}] $where``, kept for smooth migration from TXLib to TXTk only.

# txMessagebox _message_ _?title?_ _?flag?_
Creates a new message box with text _message_ and title _title_ (if specified, otherwise with title "TXLin tells you something"). The _flag_ value can be specified if you don't want to create a simple message box with only one button. The value of _flag_ can be either ``ok``, ``okcancel`` or ``yesno``.

# txArc _x0_ _y0_ _x1_ _y1_ _startAngle_ _totalAngle_ _?where?_
Draws an arc that starts in {_x0_, _y0_} and ends in {_x1_, _y1_} with angles _startAngle_ and _totalAngle_ on the canvas _where_ (if _where_ is not specified, the arc is drawn on the current canvas).

The arc will be filled with the fill pen and its border will be drawn using the border pen.

# txPie _x0_ _y0_ _x1_ _y1_ _startAngle_ _totalAngle_ _?where?_
Draws a pie that starts in {_x0_, _y0_} and ends in {_x1_, _y1_} with angles _startAngle_ and _totalAngle_ on the canvas _where_ (if _where_ is not specified, the pie is drawn on the current canvas).

The pie will be filled with the fill pen and its border will be drawn using the border pen.

# txChord _x0_ _y0_ _x1_ _y1_ _startAngle_ _totalAngle_ _?where?_
Draws a chord that starts in {_x0_, _y0_} and ends in {_x1_, _y1_} with angles _startAngle_ and _totalAngle_ on the canvas _where_ (if _where_ is not specified, the chord is drawn on the current canvas).

The chord will be filled with the fill pen and its border will be drawn using the border pen.

# txDrawMan _sizeX sizeY color handL handR twist head eyes wink crazy smile hair wind_
I guess it will draw a stickman, but you should try it out first and see what happens.

# txTriangle _x1 y1 x2 y2 x3 y3 ?where?_
Draws a triangle following the specified points on the canvas _where_ (if _where_ is not specified, the triangle is drawn on the current canvas).

# txBegin
Alias for ``txUpdateWindow 0``, kept for smooth migration from TXLib to TXTk only.

# txEnd
Alias for ``txUpdateWindow 1``, kept for smooth migration from TXLib to TXTk only.

# txRedrawWindow
Manually runs Tk's ``update`` function.

# txDestroyWindow _canvas_
Closes and removes the canvas _canvas_.

# txTextOut _x y textv ?where?_
Draws the text _textv_ in {_x_, _y_} on the canvas _where_ (if _where_ is not specified, the text is drawn on the current canvas).

The text will be drawn using the border pen and the earlier specified font.

# txReplaceFont _name sizeY ?weight?_
Sets the Tk font to _name_ and resizes it to _sizeY_. If _weight_ is specified, the necessary text decorations are also applied.

# txFontExist _name_
Returns 0 if font with name _name_ does not exist, otherwise, returns 1.

# txImage _x0_ _y0_ _filename_ _?where?_
Draws the image in {_x_, _y_} on the canvas _where_ (if _where_ is not specified, the image is drawn on the current canvas).

Unlike TXLib's txLoadImage, the image is loaded on an existing canvas and can be BMP, JPEG or PNG (if you use Tcl/Tk 8.6 or newer).

# txMousePos
Returns the list the first element of which is the X position of the mouse and the second element of which is the Y position of the mouse.

# txMouseX
Returns the X position of the mouse.

# txMouseY
Returns the Y position of the mouse.

# txCatchMouse _?shouldEat?_
If you are a cat, then this function will assist you in catching and eating a mouse or a rat. But, obviously, you're not a cat, so instead you'll get a funky message. In other words, see this function yourself.

# txSetConsoleColor _?fg?_
If _fg_ was not specified, resets the terminal text color to the default one.

Otherwise, the terminal text color is set to _fg_ and all the text that you'll ``puts`` to stdout from now on will be colored with the specified color.

Available colors:
- ``default``
- ``red``
- ``green``
- ``cyan``
- ``yellow``
- ``magenta``
- ``grey`` (or ``gray``)
- ``white``

# txGetConsoleColor
Returns the current terminal text color name.