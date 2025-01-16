# Tile Mode
The display is tile based. In the lower 3 bits of register $022A you can change the tile mode.

| value | tile mode |
| --- | --- |
| 0 | 1x1 pixels |
| 1 | 2x2 pixels |
| 2 | 4x4 pixels |
| 3 | 8x8 pixels |
| 4 | 16x16 pixels |
| 5 | 32x32 pixels |
| 6 | 64x64 pixels |
| 7 | 128x128 pixels |

# Tilemap

A tilemap defines which tile should be display where on the screen. The tilemap start in memory is defined in Register $022D (Word). Width and height are stored in registers $022B and $022C. Each entry of the tilemap is a byte. This limits the possible length of the tileset to 256 tiles.

# Tileset

A tileset defines all the possible tiles used in the tilemap. The tileset start in memory is defined in Register $022F (Word). The length of the tileset (how many entries) is stored in Register $0231 and is therefore limited to a maximum of 256 entries.

# Tile Updates

A tile is redrawn on the screen if it's entry in the tilemap changes. It keeps it's color even if the active color table is changed. You need to trigger a complete screen redraw if you want the changes of a palette switch should have an effect on all tiles.