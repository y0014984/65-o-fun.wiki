| address | category | usage |
| --- | --- | --- |
| $0200 | Keyscan | KeyA, KeyB, KeyC, KeyD, KeyE, KeyF, KeyG, KeyH |
| $0201 | Keyscan | KeyI, KeyJ, KeyK, KeyL, KeyM, KeyN, KeyO, KeyP |
| $0202 | Keyscan | KeyQ, KeyR, KeyS, KeyT, KeyU, KeyV, KeyW, KeyX |
| $0203 | Keyscan | KeyY, KeyZ, Digit1, Digit2, Digit3, Digit4, Digit5, Digit6 |
| $0204 | Keyscan | Digit7, Digit8, Digit9, Digit0, Minus, Equal, Comma, Period|
| $0205 | Keyscan | Shift, Control, Alt, Meta, Tab, CapsLock, Space, Slash |
| $0206 | Keyscan | ArrowLeft, ArrowRight, ArrowUp, ArrowDown, Enter, Backspace, Escape, Backslash |
| $0207 | Keyscan | F1, F2, F3, F4, F5, F6, F7, F8 |
| $0208 | Keyscan | F9, F10, Semicolon, Quote, BracketLeft, BracketRight, Backquote, IntlBackslash |
| $0209 | Keyscan | PageUp, PageDown, Home, End, Insert, Delete, Print, XXX |
| $020A | ~~Graphics~~ | ~~Foreground Color~~ |
| $020B | ~~Graphics~~ | ~~Background Color~~ |
| $020C-$020D | Datetime | Year  |
| $020E | Datetime | Weekday 0-6 starting at Sunday (low Nibble) Month 0-11 starting at January (high Nibble) |
| $020F | Datetime | Day 1-31 |
| $0210 | Datetime | Hours 0-23 |
| $0211 | Datetime | Minutes 0-59 |
| $0212 | Datetime | Seconds 0-59 |
| $0213-$0216 | Datetime | Milliseconds since computer turned on |
| $0217-$0218 | Storage | Address of read/write buffer |
| $0219 | Storage | Length of read/write buffer |
| $021A-$021B | Storage | Address of command buffer |
| $021C | Storage | Length of command buffer |
| $021D | Storage | Return value |
| $021E | Storage | Last error type |
| $021F | Storage | Command Flow |
| $0220 | Graphics | Frame Counter (alternating 0-60 @ 60 FPS) |
| $0221 | Random | Min Random Value: Default 0; Min 0; Max 255 |
| $0222 | Random | Max Random Value: Default 255; Min 0; Max 255 |
| $0223 | Random | Random Value between Min (inclusive) and Max (inclusive) |
| $0224 | Sound | 2 Bits Waveform / 6 Bits Duration * 10 in ms |
| $0225-$0226 | Sound | Frequency |
| $0227 | Graphics | Color Mode 3 Bits? 0(Invisible)/1/2/4/8/16/32/64 Colors |
| $0228-$0229 | Graphics | Address of Color Table |
| $022A | Graphics | Tile Mode 3 Bits? 0x0(Invisible)/1x1/2x2/4x4/8x8/16x16/32x32/64x64 Pixels and 1 Bit Tile Oritentation: left->right or top->bottom |
| $022B | Graphics | Tile Map Width |
| $022C | Graphics | Tile Map Height |
| $022D-$022E | Graphics | Address of Tile Map |
| $022F-$0230 | Graphics | Address of Tile Set (Font with Codepage 437 by default) |
| $0231 | Graphics | Tile Set Length |