# Frame Commands
Below is a table of frame commands that are currently supported in **ugly** alongside their native Javascript equivalents. **ugly** is stricter than Javascript in some commands as far as what it considers valid parameters. Notable differences are...noted.

---

##### `clear_rect x y width height`
- **JS equivalent:** `context.clearRect ()`
- **Parameters:**
    - `x`: The `x` parameter of the top left corner of the rectangle
    - `y`: The `y` parameter of the top left corner of the rectangle
    - `width`: The width of the rectangle, in pixels. (Must be non-negative)
    - `height`: The height of the rectangle, in pixels. (Must be non-negative)
- **Description:** Clears the specified rectangle on the canvas.

##### `fill_style_color r g b a`
- **JS equivalent:** `context.fillStyle`
- **Parameters:**
    - `r`: The red component of the color (integer, 0-255)
    - `g`: The green component of the color (integer, 0-255)
    - `b`: The blue component of the color (integer, 0-255)
    - `a`: The alpha component of the color (float, 0.0-1.0)
- **Description:** Set's the color used for future `fill*` commands.

##### `fill_style_linear_gradient x0 y0 x1 y1 [pos r g b a ...]`
- **JS equivalent:**

        var grd = context.createLinearGradient (x0, y0, x1, y1);
        grd.setColorstop (pos, 'rgba (r, g, b, a)');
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



