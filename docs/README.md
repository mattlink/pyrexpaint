# pyrexpaint Documentation

This document provides detailed documentation for the pyrexpaint library.

## Overview

pyrexpaint is a Python library for loading REXPaint `.xp` files. It provides a simple interface to access image data including characters, foreground colors, and background colors for each tile.

## Installation

```bash
pip install pyrexpaint
```

## Module Contents

### Functions

#### `load(file_name: str) -> List[ImageLayer]`

Load a REXPaint `.xp` file and parse its contents.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `file_name` | `str` | Path to the `.xp` file to load |

**Returns:**

A list of `ImageLayer` objects representing each layer in the image.

**Raises:**

- `FileNotFoundError`: If the specified file does not exist
- `gzip.BadGzipFile`: If the file is not a valid gzip-compressed file

**Example:**

```python
import pyrexpaint

layers = pyrexpaint.load("artwork.xp")
print(f"Loaded {len(layers)} layer(s)")
```

### Classes

#### `ImageLayer`

A dataclass representing a single layer in a REXPaint image.

**Attributes:**

| Attribute | Type | Description |
|-----------|------|-------------|
| `width` | `int` | Width of the layer in tiles (columns) |
| `height` | `int` | Height of the layer in tiles (rows) |
| `tiles` | `List[Tile]` | All tiles in this layer, stored in column-major order |

**Note on tile ordering:** Tiles are stored in column-major order (columns first, then rows). The tile at position (x, y) can be accessed using index `x + y * height`.

#### `Tile`

A dataclass representing a single tile (cell) in an image layer.

**Attributes:**

| Attribute | Type | Range | Description |
|-----------|------|-------|-------------|
| `ascii_code` | `bytes` | - | The character as raw bytes (4 bytes, use `.decode("cp437")` to get string) |
| `fg_r` | `int` | 0-255 | Foreground color red component |
| `fg_g` | `int` | 0-255 | Foreground color green component |
| `fg_b` | `int` | 0-255 | Foreground color blue component |
| `bg_r` | `int` | 0-255 | Background color red component |
| `bg_g` | `int` | 0-255 | Background color green component |
| `bg_b` | `int` | 0-255 | Background color blue component |

## Usage Examples

### Basic Usage

```python
import pyrexpaint

# Load an image
layers = pyrexpaint.load("sprite.xp")

# Get the first layer
layer = layers[0]
print(f"Dimensions: {layer.width}x{layer.height}")
print(f"Total tiles: {len(layer.tiles)}")
```

### Accessing Tiles by Position

```python
def get_tile_at(layer, x, y):
    """Get tile at column x, row y."""
    if 0 <= x < layer.width and 0 <= y < layer.height:
        index = x + y * layer.height
        return layer.tiles[index]
    return None

# Get the tile at position (5, 10)
tile = get_tile_at(layer, 5, 10)
if tile:
    char = tile.ascii_code.decode("cp437").replace(chr(0), " ")
    print(f"Character at (5, 10): '{char}'")
```

### Iterating Over All Tiles with Coordinates

```python
def iterate_tiles(layer):
    """Iterate over all tiles with their (x, y) coordinates."""
    for x in range(layer.width):
        for y in range(layer.height):
            index = x + y * layer.height
            tile = layer.tiles[index]
            yield x, y, tile

# Print all non-empty characters
for x, y, tile in iterate_tiles(layer):
    char = tile.ascii_code.decode("cp437")
    if char != chr(0):  # Not empty
        print(f"({x}, {y}): '{char}'")
```

### Working with Colors

```python
def get_colors(tile):
    """Extract foreground and background colors as tuples."""
    fg = (tile.fg_r, tile.fg_g, tile.bg_b)
    bg = (tile.bg_r, tile.bg_g, tile.bg_b)
    return fg, bg

def is_transparent(tile):
    """Check if a tile has a transparent background.

    REXPaint uses magenta (255, 0, 255) to indicate transparency.
    """
    return tile.bg_r == 255 and tile.bg_g == 0 and tile.bg_b == 255

# Find all non-transparent tiles
for x, y, tile in iterate_tiles(layer):
    if not is_transparent(tile):
        fg, bg = get_colors(tile)
        char = tile.ascii_code.decode("cp437")
        print(f"({x}, {y}): '{char}' fg={fg} bg={bg}")
```

### Multi-Layer Compositing

```python
def composite_layers(layers):
    """Composite multiple layers into a single layer.

    Later layers are drawn on top of earlier layers.
    Transparent tiles (magenta background) show the layer below.
    """
    if not layers:
        return None

    # Start with the first layer as base
    width = layers[0].width
    height = layers[0].height
    result = [None] * (width * height)

    for layer in layers:
        for x in range(layer.width):
            for y in range(layer.height):
                index = x + y * layer.height
                tile = layer.tiles[index]

                # Skip transparent tiles
                if tile.bg_r == 255 and tile.bg_g == 0 and tile.bg_b == 255:
                    continue

                result[index] = tile

    return result

# Composite all layers
layers = pyrexpaint.load("multi_layer.xp")
composited = composite_layers(layers)
```

### Converting to Different Formats

#### To a 2D Array

```python
def to_2d_array(layer):
    """Convert a layer to a 2D array indexed as array[y][x]."""
    array = []
    for y in range(layer.height):
        row = []
        for x in range(layer.width):
            index = x + y * layer.height
            tile = layer.tiles[index]
            char = tile.ascii_code.decode("cp437").replace(chr(0), " ")
            row.append(char)
        array.append(row)
    return array

# Convert to 2D array
char_grid = to_2d_array(layer)
for row in char_grid:
    print("".join(row))
```

#### To Plain Text

```python
def to_text(layer):
    """Convert a layer to a plain text string."""
    lines = []
    for y in range(layer.height):
        line = ""
        for x in range(layer.width):
            index = x + y * layer.height
            tile = layer.tiles[index]
            char = tile.ascii_code.decode("cp437").replace(chr(0), " ")
            line += char
        lines.append(line.rstrip())

    # Remove trailing empty lines
    while lines and not lines[-1]:
        lines.pop()

    return "\n".join(lines)

# Export as text
text_output = to_text(layer)
print(text_output)
```

## Character Encoding

REXPaint uses [Code Page 437](https://en.wikipedia.org/wiki/Code_page_437) (CP437) for character encoding. This is the original IBM PC character set, which includes:

- Standard ASCII characters (0-127)
- Extended characters (128-255): box drawing, block elements, mathematical symbols, etc.

To decode characters:

```python
# Basic decoding
char = tile.ascii_code.decode("cp437")

# Handle null bytes (empty tiles)
char = tile.ascii_code.decode("cp437").replace(chr(0), " ")
```

## File Format Details

The `.xp` format is gzip-compressed binary data with the following structure:

### Header (8 bytes)
- **Version** (int32, little-endian): File format version
- **Layer Count** (int32, little-endian): Number of layers in the image

### Per-Layer Data
- **Width** (int32, little-endian): Layer width in tiles
- **Height** (int32, little-endian): Layer height in tiles
- **Tiles**: (width × height) tiles, each 10 bytes

### Per-Tile Data (10 bytes)
- **ASCII Code** (4 bytes): Character code
- **Foreground R** (1 byte): Red component (0-255)
- **Foreground G** (1 byte): Green component (0-255)
- **Foreground B** (1 byte): Blue component (0-255)
- **Background R** (1 byte): Red component (0-255)
- **Background G** (1 byte): Green component (0-255)
- **Background B** (1 byte): Blue component (0-255)

## Troubleshooting

### "UnicodeDecodeError" when decoding characters

Make sure to use CP437 encoding:

```python
# Correct
char = tile.ascii_code.decode("cp437")

# Incorrect - will fail on extended characters
char = tile.ascii_code.decode("utf-8")
```

### Tiles appear in wrong positions

Remember that tiles are stored in column-major order. If your rendering appears rotated or mirrored, check your index calculation:

```python
# Correct: column-major (x varies fastest)
index = x + y * layer.height

# Incorrect: row-major
index = y + x * layer.width
```

### Colors look wrong

REXPaint uses standard RGB values (0-255). If colors appear incorrect:

1. Make sure you're not swapping R, G, B order
2. Check if your rendering library expects different color ranges (some use 0.0-1.0 floats)
3. Verify you're using `fg_*` for foreground and `bg_*` for background
