![pyrexpaint-logo](https://user-images.githubusercontent.com/9204112/150735182-551ebe2d-882e-4c46-ab44-1dcbc7cb9751.PNG)

[![PyPI version](https://badge.fury.io/py/pyrexpaint.svg)](https://badge.fury.io/py/pyrexpaint)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.6+](https://img.shields.io/badge/python-3.6+-blue.svg)](https://www.python.org/downloads/)

# pyrexpaint

A Python library for loading [REXPaint](https://www.gridsagegames.com/rexpaint/index.html) `.xp` files.

REXPaint is a powerful ASCII art editor created by Josh Ge (Kyzrati), widely used in the roguelike game development community for creating sprites, maps, UI mockups, and other ASCII-based artwork.

## Features

- Load `.xp` files exported from REXPaint
- Access individual tiles with their ASCII characters and RGB colors
- Support for multi-layer images
- Simple, minimal API with a single `load()` function

## Installation

Install from PyPI:

```bash
pip install pyrexpaint
```

Or install from source:

```bash
git clone https://github.com/mattlink/pyrexpaint
pip install ./pyrexpaint
```

## Quick Start

```python
import pyrexpaint

# Load an .xp file
image_layers = pyrexpaint.load("hello.xp")

# Access the first layer
layer = image_layers[0]
print(f"Image dimensions: {layer.width}x{layer.height}")

# Access individual tiles
for tile in layer.tiles:
    char = tile.ascii_code.decode("cp437")  # Decode using Code Page 437
    print(f"Character: {char}, FG: ({tile.fg_r}, {tile.fg_g}, {tile.fg_b})")
```

## API Reference

### `load(file_name: str) -> List[ImageLayer]`

Loads an `.xp` file and returns a list of image layers.

**Parameters:**
- `file_name` (str): Path to the `.xp` file

**Returns:**
- List of `ImageLayer` objects, one for each layer in the REXPaint image

### `ImageLayer`

A dataclass representing a single layer in a REXPaint image.

| Attribute | Type | Description |
|-----------|------|-------------|
| `width` | `int` | Width of the layer in tiles |
| `height` | `int` | Height of the layer in tiles |
| `tiles` | `List[Tile]` | List of tiles in column-major order |

### `Tile`

A dataclass representing a single tile (cell) in an image layer.

| Attribute | Type | Description |
|-----------|------|-------------|
| `ascii_code` | `bytes` | The ASCII character as raw bytes (decode with `cp437`) |
| `fg_r` | `int` | Foreground red component (0-255) |
| `fg_g` | `int` | Foreground green component (0-255) |
| `fg_b` | `int` | Foreground blue component (0-255) |
| `bg_r` | `int` | Background red component (0-255) |
| `bg_g` | `int` | Background green component (0-255) |
| `bg_b` | `int` | Background blue component (0-255) |

## Working with Tiles

### Tile Ordering

Tiles are stored in **column-major order**. To access a tile at position (x, y):

```python
def get_tile(layer, x, y):
    index = x + y * layer.height
    return layer.tiles[index]
```

### Character Decoding

REXPaint uses [Code Page 437](https://en.wikipedia.org/wiki/Code_page_437) encoding for characters. Decode the `ascii_code` bytes to get the actual character:

```python
tile = layer.tiles[0]
character = tile.ascii_code.decode("cp437")

# Handle null characters (empty tiles)
character = character.replace(chr(0), " ")
```

### Working with Colors

Each tile has foreground and background colors as RGB values (0-255):

```python
tile = layer.tiles[0]

# Get foreground color as tuple
fg_color = (tile.fg_r, tile.fg_g, tile.fg_b)

# Get background color as tuple
bg_color = (tile.bg_r, tile.bg_g, tile.bg_b)

# Check for transparent background (REXPaint uses magenta: 255, 0, 255)
is_transparent = (tile.bg_r == 255 and tile.bg_g == 0 and tile.bg_b == 255)
```

## Multi-Layer Support

REXPaint images can contain multiple layers. The `load()` function returns all layers:

```python
image_layers = pyrexpaint.load("multi_layer.xp")

for i, layer in enumerate(image_layers):
    print(f"Layer {i}: {layer.width}x{layer.height}, {len(layer.tiles)} tiles")
```

When rendering, layers are typically drawn from first to last, with later layers on top. Tiles with transparent backgrounds (magenta: RGB 255, 0, 255) should let lower layers show through.

## Examples

### Rendering with ncurses

The `examples/` directory includes a demo that renders an `.xp` file to the terminal using ncurses:

```bash
cd examples
python hello-ncurses.py
```

This loads `hello.xp` and displays it in the terminal. Press any key to exit.

### Converting to PIL/Pillow Image

```python
from PIL import Image
import pyrexpaint

# Load the .xp file
layers = pyrexpaint.load("image.xp")
layer = layers[0]

# Create a new image (8x8 pixels per character cell)
cell_width, cell_height = 8, 8
img = Image.new("RGB", (layer.width * cell_width, layer.height * cell_height))

# Fill with background colors (simplified - doesn't render characters)
for i, tile in enumerate(layer.tiles):
    x = (i // layer.height) * cell_width
    y = (i % layer.height) * cell_height
    bg_color = (tile.bg_r, tile.bg_g, tile.bg_b)

    for px in range(cell_width):
        for py in range(cell_height):
            img.putpixel((x + px, y + py), bg_color)

img.save("output.png")
```

## About the .xp File Format

The `.xp` format is a gzip-compressed binary format. The structure is:

1. **Header** (8 bytes):
   - Version number (4 bytes, little-endian int32)
   - Number of layers (4 bytes, little-endian int32)

2. **For each layer**:
   - Layer width (4 bytes, little-endian int32)
   - Layer height (4 bytes, little-endian int32)
   - Tile data (10 bytes per tile, in column-major order)

3. **Tile data** (10 bytes each):
   - ASCII code (4 bytes)
   - Foreground RGB (3 bytes: R, G, B)
   - Background RGB (3 bytes: R, G, B)

## Requirements

- Python 3.6+
- No external dependencies (uses only Python standard library)

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE.md](LICENSE.md) file for details.

## Related Projects

- [REXPaint](https://www.gridsagegames.com/rexpaint/index.html) - The ASCII art editor by Josh Ge (Kyzrati)
- [python-tcod](https://github.com/libtcod/python-tcod) - Python bindings for libtcod, which also supports loading .xp files
