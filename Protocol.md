# Protocol

This page will define the format in which **ugly** expects to read commands.

---

## Chunks

**ugly** expects commands to be divided into *chunks*. A chunk is simply a group of related commands. **ugly** supports two types of chunks:
- **CONFIG** - config chunks define settings that are constant and will be used throughout the render such as background color, external resources, and canvas size.
- **FRAME** - A frame chunk defines the commands that will be on a single frame. Every frame chunk represents a redrawing of the canvas

## Syntax

The **ugly** syntax is fairly straightforward. Every chunk declaration and every command should be on its own line. Additionally, every parameter for a given command should be separated by at least one space.

To declare a chunk simply output its name on its own line prefixed by a `$`. After you've finished declaring all the commands for a particular chunk, you should close the chunk by writing the chunk name prefixed by `$END_` on a new line.

**ugly** does not require that a `CONFIG` chunk be specified. However, if a `CONFIG` chunk is specified, there can only be one and it must be the first chunk declared.

### Example
Here's a sample of what an input to **ugly** might look like:

    $CONFIG
    letterbox_color 0 0 0
    canvas_size 1980 1020
    $END_CONFIG

    $FRAME
    fill_style_color 255 0 0 1
    fill_rect 400 400 100 100
    $END_FRAME

    $FRAME
    ...
    $END_FRAME
    ...
    ...
    ...

## Supported Commands
**ugly** supports just about every command available to a native HTML5 canvas. For a list of these commands and their parameters, see the [Commands](https://github.com/williamg/ugly/wiki/Commands) wiki page.