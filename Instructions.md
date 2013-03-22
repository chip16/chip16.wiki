# Chip16 Instructions
Abbreviations | Meaning | | Abbreviations | Meaning
--- | --- | --- | --- | ---
`HH` | _high_ byte of a word  | | `FG` | screen foreground layer
`LL` | _low_ byte of a word  | | `BG` | background color index
`N` | _nibble_ (4-bit value)  | | `hflip` | horizontal sprite flip
`X, Y, Z` | 4-bit register identifiers | | `vflip` | vertical sprite flip

***

## 0x - Misc/Video/Audio
Opcode (Hex) | Mnemonic | Usage | Flags affected
--- | --- | --- | ---  
00 00 00 00 | `NOP` | No operation. |  
01 00 00 00 | `CLS` | Clear `FG`, `BG` = 0. | 
02 00 00 00 | `VBLNK` | Wait for VBlank. If (!vblank) `PC` -= 4; | 
03 00 0N 00 | `BGC N` | Set background color to index `N` (0 is black). | 
04 00 LL HH | `SPR HHLL` | Set sprite width (`LL`) and height (`HH`). | 
05 YX LL HH | `DRW RX, RY, HHLL` | Draw sprite from address `HHLL` at (`RX`, `RY`). | `C`
06 YX 0Z 00 | `DRW RX, RY, RZ` | Draw sprite from address pointed by RZ at (RX, RY). | `C`
07 0X LL HH | `RND RX, HHLL` | Store random number in `RX` (max. `HHLL`). | 
08 00 00 00 | `FLIP 0, 0` | Set `hflip` = false, `vflip` = false | 
08 00 00 01 | `FLIP 0, 1` | Set `hflip` = false, `vflip` = true | 
08 00 00 02 | `FLIP 1, 0` | Set `hflip` = true,  `vflip` = false | 
08 00 00 03 | `FLIP 1, 1` | Set `hflip` = true,  `vflip` = true | 
09 00 00 00 | `SND0` | Stop playing sounds. | 
0A 00 LL HH | `SND1 HHLL` | Play 500Hz tone for `HHLL` ms. |
0B 00 LL HH | `SND2 HHLL` | Play 1000Hz tone for `HHLL` ms. |
0C 00 LL HH | `SND3 HHLL` | Play 1500Hz tone for `HHLL` ms. |
0D 0X LL HH | `SNP RX, HHLL` | Play tone from address pointed by `RX` for `HHLL` ms. |
0E AD SR VT | `SNG AD, VTSR` | Set sound generation parameters. | 