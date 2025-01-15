# Color Modes

In register $0227 is stored which color mode should be used. The 3 lowest bits define the color mode.

| Value | Amount of Colors |
| --- | --- |
| 0 = XXXXX000 | 0 Colors (Inivisible Display) --> not implemented |
| 1 = XXXXX001 | 1 Color (Background is Transparent) --> not implemented |
| 2 = XXXXX010 | 2 Colors (Foreground and Background Color, used in BIOS) Default Mode |
| 3 = XXXXX011 | 4 Colors |
| 4 = XXXXX100 | 8 Colors |
| 5 = XXXXX101 | 16 Colors |
| 6 = XXXXX110 | 32 Colors |
| 7 = XXXXX111 | 64 Colors |

# Color Table

In register $0228-$0229 the start address of the currently used color table is stored. The color table is cusomizeable.

## Color Format

For every color in the color table 4 Bytes are used: 1 byte each for Red, Green and Blue and also 1 Byte as Alpha
