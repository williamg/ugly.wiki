# Frame Commands
Below is a table of frame commands that are currently supported in **ugly** alongside their native Javascript equivalents. **ugly** is stricter than Javascript in some commands as far as what it considers valid parameters. Notable differences are...noted.

---

##### `clear_rect x y width height`
- **JS equivalent:** `context.clearRect (x, y, width, height)`
- **Parameters:**
    - `x`: The `x` parameter of the top left corner of the rectangle
    - `y`: The `y` parameter of the top left corner of the rectangle
    - `width`: The width of the rectangle, in pixels. (Must be non-negative)
    - `height`: The height of the rectangle, in pixels. (Must be non-negative)
- **Description:** Clears the specified rectangle on the canvas.

##### `fill_style_color r g b a`
- **JS equivalent:** `context.fillStyle = 'rgba(r, g, b, a)'`
- **Parameters:**
    - `r`: The red component of the color (integer, 0-255)
    - `g`: The green component of the color (integer, 0-255)
    - `b`: The blue component of the color (integer, 0-255)
    - `a`: The alpha component of the color (float, 0.0-1.0)
- **Description:** Sets the color used for future `fill*` commands.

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

##### `rect x y width height`
- **JS equivalent:** `context.rect (x, y, width, height)`
- **Parameters:**
    - `x`: The `x` parameter of the top left corner of the rectangle
    - `y`: The `y` parameter of the top left corner of the rectangle
    - `width`: The width of the rectangle, in pixels. (Must be non-negative)
    - `height`: The height of the rectangle, in pixels. (Must be non-negative)
- **Description:** Creates the specified rectangular path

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