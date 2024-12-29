# Color Modes

- 64FB or 64-2 means 2 colors per tile. (1 Bit per pixel, defining the color: foreground or background). Each color is from a 64 colors palette.
- 64-4 means 4 colors per tile. (2 Bits per pixel, defining 1 of possible 4 colors.) Each color is from a 64 colors palette.
- 64-8
- 64-16
- ...

## Color Mode 64FB (Default)

- Register $020A Foreground Color
- Register $020B Background Color

# Color Format

64 RGB-based Colors, 2 Bits for each RGB Channel (4x4x4 = 64 Colors) and 2 Bits for Alpha.

| Register |
| --- |
| RRGGBBAA |

Per color channel you can have 4 color values 0/1/2/3 which is equivalent to 0/85/170/255 or $00/$55/$AA/$FF

## Color Palette

![65-o-fun-color-palette](https://github.com/user-attachments/assets/027da127-4f34-403a-b595-c661b68e9ede)
