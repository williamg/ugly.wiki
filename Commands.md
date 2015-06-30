# Config Commands
Below is a list of supported configuration commands

##### `canvas_size width height`
- **Parameters:**
    - `width`: Sets the width of the canvas in pixels
    - `height`: Sets the height of the canvas in pixels
- **Default:** 640x480
- **Description:** Sets the size of the canvas

##### `fullscreen choice`
- **Parameters:**
    - `choice`: A boolean value (`true` or `false`)
- **Default:** `true`
- **Description:** If `fullscreen` is true, the canvas will automatically resize to be as large as possible
while maintaining the aspect ratio defined by `canvas_size`. Note, this doesn't affect the canvas coordinate system it merely scales the display.

##### `letterbox_color r g b`
- **Parameters:**
    - `r`: The red component of the color
    - `g`: The green component of the color
    - `b`: The blue component of the color
- **Default:** 0 0 0 (black)
- **Description:** Sets the color for the regions of the viewer not covered by the canvas

##### `load_image name source`
- **Parameters:**
    - `name`: The name to associate with this image; should be surrounded by double quotes
    - `source`: The source (url) to this image; should be surrounded by double quotes
- **Description:** Loads an image and saves it for use in frame commands

# Frame Commands
Below is a table of frame commands that are currently supported in **ugly** alongside their native Javascript equivalents. **ugly** is stricter than Javascript in some commands as far as what it considers valid parameters. Notable differences are...noted.

---

##### `arc x y r sAngle eAngle`
- **JS equivalent:** `context.arc (x, y, r, sAngle, eAngle)`
- **Parameters:**
    - `x`: The `x` parameter of the center of the arc
    - `y`: The `y` parameter of the center of the arc
    - `r`: The radius of the arc
    - `sAngle`: The starting angle in radians
    - `eAngle`: The ending angle in radians
- **Description:** Draws an arc onto the canvas

##### `arc_to x1 y1 x2 y2 r`
- **JS equivalent:** `context.arcTo (x1, y1, x2, y2, r)`
- **Parameters:**
    - `x1`: The x coordinate of the first point
    - `y1`: The y coordinate of the first point
    - `x2`: The x coordinate of the second point
    - `y2`: The y coordinate of the second point
    - `r`: The radius of the arc between the two points
- **Description:** Draws an arc between two tangents

##### `begin_path`
- **JS equivalent:** `context.beginPath ()`
- **Parameters:** None
- **Description:** Starts a new path

##### `bezier_curve_to cp1x cp1y cp2x cp2y x y`
- **JS equivalent:** `context.bezierCurveTo (cp1x, cp1y, cp2x, cp2y, x, y)`
- **Parameters:**
    - `cp1x`: The x coordinate of the first control point
    - `cp1y`: The y coordinate of the first control point
    - `cp2x`: The x coordinate of the second control point
    - `cp2y`: The y coordinate of the second control point
    - `x`: The x coordinate of the ending  point
    - `y`: The y coordinate of the ending  point
- **Description:** Draws a bezier curve with the specified control point to the end point

##### `clear_rect x y width height`
- **JS equivalent:** `context.clearRect (x, y, width, height)`
- **Parameters:**
    - `x`: The `x` parameter of the top left corner of the rectangle
    - `y`: The `y` parameter of the top left corner of the rectangle
    - `width`: The width of the rectangle, in pixels. (Must be non-negative)
    - `height`: The height of the rectangle, in pixels. (Must be non-negative)
- **Description:** Clears the specified rectangle on the canvas.

##### `clip`
- **JS equivalent:** `context.clip ()`
- **Parameters:** None
- **Description:** Clip a region. All future drawing will only be displayed if it is within the region

##### `close_path`
- **JS equivalent:** `context.closePath ()`
- **Parameters:** None
- **Description:** Closes the current path back to the starting point

##### `draw_image imageName x y`
- **JS equivalent:** `context.drawImage (..., x, y)`
- **Parameters:**
    - `imageName`: The name of the image that was used when the image was loaded with `load_image`; should be surrounded by double-quotes
    - `x`: The x coordinate at which to draw the image
    - `y`: The y coordinate at which to draw the image
- **Description:** Draws the image on the canvas

##### `fill`
- **JS equivalent:** `context.fill ()`
- **Parameters:** None
- **Description:** Fills the current path

##### `fill_style_color r g b a`
- **JS equivalent:** `context.fillStyle = 'rgba(r, g, b, a)'`
- **Parameters:**
    - `r`: The red component of the color (integer, 0-255)
    - `g`: The green component of the color (integer, 0-255)
    - `b`: The blue component of the color (integer, 0-255)
    - `a`: The alpha component of the color (float, 0.0-1.0)
- **Description:** Sets the color used for future `fill*` commands.

##### `fill_style_image_pattern imageName repeatType`
- **JS equivalent:**

        var pat = context.createPattern (..., repeatType);
        context.fillStyle = pat;
- **Parameters:**
    - `imageName`: The name of the image to load as dictated by `load_image`; should be surrounded by double-quotes
    - `repeatType`: How the pattern should be repeated (options are `repeat`, `repeat-x`, `repeat-y`, or `no-repeat`)
- **Description:** Sets the current fill style to the image pattern

##### `fill_style_linear_gradient x0 y0 x1 y1 [pos r g b a ...]`
- **JS equivalent:**

        var grd = context.createLinearGradient (x0, y0, x1, y1);
        grd.addColorStop (pos, 'rgba (r, g, b, a)');
        ....
        context.fillStyle = grd;
- **Parameters:**
    - `x0`: The x location of the starting point of the gradient
    - `y0`: The y location of the starting point of the gradient
    - `x1`: The x location of the ending point of the gradient
    - `y1`: The y location of the ending point of the gradient
    - `pos`: A colorstop position (float, 0.0-1.0). There can be as many `pos` arguments as desired, so long as each is proceeded by a color definition.
    - `r`: The red component of the color (integer, 0-255)
    - `g`: The green component of the color (integer, 0-255)
    - `b`: The blue component of the color (integer, 0-255)
    - `a`: The alpha component of the color (float, 0.0-1.0)
- **Description:** Creates a linear gradient and sets it as the canvas's fill style.

##### `fill_style_radial_gradient x0 y0 r0 x1 y1 r1 [pos r g b a ...]`
- **JS equivalent:**

        var grd = context.createRadialGradient (x0, y0, r0, x1, y1. r1);
        grd.addColorStop (pos, 'rgba (r, g, b, a)');
        ....
        context.fillStyle = grd;
- **Parameters:**
    - `x0`: The x location of the starting center of the gradient
    - `y0`: The y location of the starting center of the gradient
    - `r0`: The radius of the inner circle (must be non-negative)
    - `x1`: The x location of the ending center of the gradient
    - `y1`: The y location of the ending center of the gradient
    - `r1`: The radius of the ending circle (must be non-negative)
    - `pos`: A colorstop position (float, 0.0-1.0). There can be as many `pos` arguments as desired, so long as each is proceeded by a color definition.
    - `r`: The red component of the color (integer, 0-255)
    - `g`: The green component of the color (integer, 0-255)
    - `b`: The blue component of the color (integer, 0-255)
    - `a`: The alpha component of the color (float, 0.0-1.0)
- **Description:** Creates a radial gradient and sets it as the canvas's fill style.

##### `fill_rect x y width height`
- **JS equivalent:** `context.fillRect (x, y, width, height)`
- **Parameters:**
    - `x`: The `x` parameter of the top left corner of the rectangle
    - `y`: The `y` parameter of the top left corner of the rectangle
    - `width`: The width of the rectangle, in pixels. (Must be non-negative)
    - `height`: The height of the rectangle, in pixels. (Must be non-negative)
- **Description:** Fills the specified rectangle with the current `fillStyle`

##### `fill_text textString x y`
- **JS equivalent:** `context.fillText ('textString', x, y)`
- **Parameters:**
    - `textString`: The text to write. It should be surrounded in double quotes (`"`) and all non-enclosing double-quotes should be escaped with `\`.
    - `x`: The x location at which to draw the text
    - `y`: The y location at which to draw the text
- **Description:** Draws filled text at the specified position

##### `font fontString`
- **JS equivalent:** `context.font = 'fontString'`
- **Parameters:**
    - `fontString`: [A CSS-style font string](https://developer.mozilla.org/en-US/docs/Web/CSS/font)
- **Description:** Sets the font used for drawing text

##### `line_cap capType`
- **JS equivalent:** `context.lineCap = capType`
- **Parameters:**
    - `capType`: Must be `butt`, `round`, or `square`.
- **Description:** Sets the line cap type

##### `line_join joinType`
- **JS equivalent:** `context.lineJoin = joinType`
- **Parameters:**
    - `capType`: Must be `bevel`, `round`, or `miter`.
- **Description:** Sets the line join type

##### `line_to x y`
- **JS equivalent:** `context.lineTo (x, y)`
- **Parameters:**
    - `x`: The x coordinate to which the line should be drawn
    - `y`: The y coordinate to which the line should be drawn
- **Description:** Draws a line to the specified point

##### `line_width width`
- **JS equivalent:** `context.lineWidth = width`
- **Parameters:**
    - `width`: Must be non-negative
- **Description:** Sets the line width

##### `miter_limit limit`
- **JS equivalent:** `context.miterLimit = limit`
- **Parameters:**
    - `limit`: Must be non-negative
- **Description:** If the `joinType` is set to `miter` this sets the maximum miter length

##### `move_to x y`
- **JS equivalent:** `context.moveTo (x, y)`
- **Parameters:**
    - `x`: The x coordinate to move to
    -`y`: The y coordinate to move to
- **Description:** Moves the pen to the specified point without drawing

##### `rect x y width height`
- **JS equivalent:** `context.rect (x, y, width, height)`
- **Parameters:**
    - `x`: The `x` parameter of the top left corner of the rectangle
    - `y`: The `y` parameter of the top left corner of the rectangle
    - `width`: The width of the rectangle, in pixels. (Must be non-negative)
    - `height`: The height of the rectangle, in pixels. (Must be non-negative)
- **Description:** Creates the specified rectangular path

##### `restore`
- **JS equivalent:** `context.restore ()`
- **Parameters:** None
- **Description:** Restores the canvas to the state when `save` was called.

##### `rotate angle`
- **JS equivalent:** `context.rotate (angle)`
- **Parameters:**
    - `angle`: The angle by which to rotate the canvas
- **Description:** Rotate future drawings by the specified angle

##### `save`
- **JS equivalent:** `context.save ()`
- **Parameters:** None
- **Description:** Save the current context. Can be restored with `restore`.

##### `scale scaleWidth scaleHeight`
- **JS equivalent:** `context.scale (scaleWidth, scaleHeight)`
- **Parameters:**
    - `scaleWidth`: A percentage by which to scale the width (must be non-negative)
    - `scaleHeight`: A percentage by which to scale the height (must be non-negative)
- **Description:** Scales future drawing and positioning by the given scale factors

##### `set_transform a b c d e f`
- **JS equivalent:** `context.setTransform (a, b, c, d, e f)`
- **Parameters:**
    - `a`: Scale the drawing horizontally
    - `b`: Skew the drawing horizontally
    - `c`: Skew the drawing vertically
    - `d`: Scale the drawing vertically
    - `e`: Move the drawing horizontally
    - `f`: Move the drawing vertically
- **Description:** Sets the tranformation matrix as defined

##### `shadow_blur blur`
- **JS equivalent:** `context.shadowBlur = blur`
- **Parameters:**
    - `blur`: Must be non-negative
- **Description:** Sets the amount to blur shadows

##### `shadow_color r g b a`
- **JS equivalent:** `context.shadowColor = 'rgba(r, g, b, a)'`
- **Parameters:**
    - `r`: The red component of the color (integer, 0-255)
    - `g`: The green component of the color (integer, 0-255)
    - `b`: The blue component of the color (integer, 0-255)
    - `a`: The alpha component of the color (float, 0.0-1.0)
- **Description:** Sets the color used for shadows

##### `shadow_offset_x xOffset`
- **JS equivalent:** `context.shadowOffsetX = xOffset`
- **Parameters:**
    - `xOffset`: The xOffset in pixels
- **Description:** Sets the x-offset of shadows

##### `shadow_offset_y yOffset`
- **JS equivalent:** `context.shadowOffsetY = yOffset`
- **Parameters:**
    - `yOffset`: The yOffset in pixels
- **Description:** Sets the y-offset of shadows

##### `stroke`
- **JS equivalent:** `context.stroke ()`
- **Parameters:** None
- **Description:** Strokes the current path

##### `stroke_rect x y width height`
- **JS equivalent:** `context.strokeRect (x, y, width, height)`
- **Parameters:**
    - `x`: The `x` parameter of the top left corner of the rectangle
    - `y`: The `y` parameter of the top left corner of the rectangle
    - `width`: The width of the rectangle, in pixels. (Must be non-negative)
    - `height`: The height of the rectangle, in pixels. (Must be non-negative)
- **Description:** Strokes the given rectangle with the current `strokeStyle`

##### `stroke_style_color r g b a`
- **JS equivalent:** `context.strokeStyle = 'rgba(r, g, b, a)'`
- **Parameters:**
    - `r`: The red component of the color (integer, 0-255)
    - `g`: The green component of the color (integer, 0-255)
    - `b`: The blue component of the color (integer, 0-255)
    - `a`: The alpha component of the color (float, 0.0-1.0)
- **Description:** Sets the color used for future `stroke*` commands.

##### `stroke_style_image_pattern imageName repeatType`
- **JS equivalent:**

        var pat = context.createPattern (..., repeatType);
        context.strokeStyle = pat;
- **Parameters:**
    - `imageName`: The name of the image to load as dictated by `load_image`; should be surrounded by double-quotes
    - `repeatType`: How the pattern should be repeated (options are `repeat`, `repeat-x`, `repeat-y`, or `no-repeat`)
- **Description:** Sets the current stroke style to the image pattern

##### `stroke_style_linear_gradient x0 y0 x1 y1 [pos r g b a ...]`
- **JS equivalent:**

        var grd = context.createLinearGradient (x0, y0, x1, y1);
        grd.addColorStop (pos, 'rgba (r, g, b, a)');
        ....
        context.strokeStyle = grd;
- **Parameters:**
    - `x0`: The x location of the starting point of the gradient
    - `y0`: The y location of the starting point of the gradient
    - `x1`: The x location of the ending point of the gradient
    - `y1`: The y location of the ending point of the gradient
    - `pos`: A colorstop position (float, 0.0-1.0). There can be as many `pos` arguments as desired, so long as each is proceeded by a color definition.
    - `r`: The red component of the color (integer, 0-255)
    - `g`: The green component of the color (integer, 0-255)
    - `b`: The blue component of the color (integer, 0-255)
    - `a`: The alpha component of the color (float, 0.0-1.0)
- **Description:** Creates a linear gradient and sets it as the canvas's stroke style.

##### `stroke_style_radial_gradient x0 y0 r0 x1 y1 r1 [pos r g b a ...]`
- **JS equivalent:**

        var grd = context.createRadialGradient (x0, y0, r0, x1, y1. r1);
        grd.addColorStop (pos, 'rgba (r, g, b, a)');
        ....
        context.strokeStyle = grd;
- **Parameters:**
    - `x0`: The x location of the starting center of the gradient
    - `y0`: The y location of the starting center of the gradient
    - `r0`: The radius of the inner circle (must be non-negative)
    - `x1`: The x location of the ending center of the gradient
    - `y1`: The y location of the ending center of the gradient
    - `r1`: The radius of the ending circle (must be non-negative)
    - `pos`: A colorstop position (float, 0.0-1.0). There can be as many `pos` arguments as desired, so long as each is proceeded by a color definition.
    - `r`: The red component of the color (integer, 0-255)
    - `g`: The green component of the color (integer, 0-255)
    - `b`: The blue component of the color (integer, 0-255)
    - `a`: The alpha component of the color (float, 0.0-1.0)
- **Description:** Creates a radial gradient and sets it as the canvas's stroke style.

##### `stroke_text textString x y`
- **JS equivalent:** `context.strokeText ('textString', x, y)`
- **Parameters:**
    - `textString`: The text to write. It should be surrounded in double quotes (`"`) and all non-enclosing double-quotes should be escaped with `\`.
    - `x`: The x location at which to draw the text
    - `y`: The y location at which to draw the text
- **Description:** Draws stroked (non-filled) text at the specified position

##### `transform a b c d e f`
- **JS equivalent:** `context.transform (a, b, c, d, e f)`
- **Parameters:**
    - `a`: Scale the drawing horizontally
    - `b`: Skew the drawing horizontally
    - `c`: Skew the drawing vertically
    - `d`: Scale the drawing vertically
    - `e`: Move the drawing horizontally
    - `f`: Move the drawing vertically
- **Description:** Applies a new trawnsformation matrix to the existing one to get a new transformation matrix. 

##### `text_align align`
- **JS equivalent:** `context.textAlign = 'align'`
- **Parameters:**
    - `align`: The type of alignment to use. (Options are `start`, `end`, `center`, `left`, or `right`)
- **Description:** Sets the text alignment used for drawing text

##### `text_baseline baseline`
- **JS equivalent:** `context.textBaseline = 'baseline'`
- **Parameters:**
    - `baseline`: The type of baseline to use. (Options are `alphabetic`, `top`, `hanging`, `middle`, `ideographic`, or `bottom`)
- **Description:** Sets the baseline used for text

##### `translate x y`
- **JS equivalent:** `context.translate (x, y)`
- **Parameters:**
    - `x`: The amount to move the origin in the x direction
    - `y`: The amount to move the origin in the y direction
- **Description:** Translates the origin by the given amounts; only affects future drawings

##### `quadratic_curve_to cpx cpy x y`
- **JS equivalent:** `context.quadraticCurveTo (cpx, cpy, x, y)`
- **Parameters:**
    - `cpx`: The x location of the control point
    - `cpy`: The y location of the control point
    - `x`: The x location to finish at
    - `y`: The y location to finish at