Resolution and Tile Mode should be changeable later via registers

# Screen Modes

| Resolution | Tile size | Tile map | Memory Region | Color mode | Annotation | implemented |
| --- | --- | --- | --- | --- | --- | --- |
| 320x240 | 2x2 | 160x120 | $0400-$4EFF (19.200 Bytes) | 64FB | | no |
| 320x240 | 4x4 | 80x60 | $0400-$16BF (4.800 Bytes) | 64FB | | no |
| 320x240 | 8x8 | 40x30 | $0400-$08CF (1.200 Bytes) | 64FB | Default | yes |
| 320x240 | 16x16 | 20x15 | $0400-$052B (300 Bytes) | 64FB | | no |
| 640x480 | 4x4 | 160x120 | $0400-$4EFF (19.200 Bytes) | 64FB | | no |
| 640x480 | 8x8 | 80x60 | $0400-$16BF (4.800 Bytes) | 64FB | | no |
| 640x480 | 16x16 | 40x30 | $0400-$08CF (1.200 Bytes) | 64FB | | no |
| 640x480 | 32x32 | 20x15 | $0400-$052B (300 Bytes) | 64FB | | no |

The default mode is used in terminal mode.

# Screen Memory

Screen memory always starts at $0400. If in Text Mode then the character in the upper left corner is at $0400. 1 Byte represents one tile.