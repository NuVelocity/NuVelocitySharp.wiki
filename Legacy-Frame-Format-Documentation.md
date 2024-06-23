Preliminary research on the frm16/24/32 format (subject to change)

```
TN: Swarm Demo (1998/07/14) uses a different frame format.
    Swarm Gold uses the newer frame format.

1  = magic byte
    * 0x31 - Ricochet Xtreme
    * 0x32 - Swarm
    * 0x35 - All Ricochet Lost Worlds variants, Wik.
1  = frame type
    * 0x08 - frm
    * 0x10 - frm16
    * 0x18 - frm24
    * 0x20 - frm32
        [TN: RLE-encoded 24-bit frames are marked as having the frm32 type]
2  = x offset
2  = y offset
2  = width
2  = height
2  = engine revision [TN: scan this]
    * 4115 (0x1310) - Reflexive Arcade DRM
    * 4108 (0x100C) - Ricochet Lost Worlds: Recharged
                        1.1 Build 29 RA, 2004/10/27
    * 4107 (0x100B) - Ricochet Lost Worlds
                        1.1 Build 33 STM, 2007/03/30 [released April 20, 2007]
    * 2847 (0x0B1F) - Ricochet Lost Worlds
    * 2846 (0x0B1E) - Ricochet Lost Worlds
                        1.0 Build 20 RA, 2005/12/15
    * 207  (0x00CF) - Swarm
    * 192  (0x00C0) - Swarm (some frm16's)
    * 190  (0x00BE) - Swarm (File Icon.frm16)
    * 189  (0x00BD) - Swarm (some frm16's, all fonts.frm32)
                        1.4 Build 262, 2003/04/21
    * 25   (0x0019) - Ricochet Xtreme
                        1.4 Build 75, 2006/12/28
    * 18   (0x0012) - Zax
                        1.0 Build 1308, 2001/08/06
    [frm24 special case]
    * 0    (0x0000) - Wik and the Fable of Souls
                        040927 (2004/09/27)
    * 74   (0x004A) - Wik and the Fable of Souls
                        070502 (2007/05/02) [released May 10, 2007]

4  = flags (AB000C00 0000000D 00000000 00000000)
    [frm16]
    B - Base              (0x00000040)
    C - Run Length Encode (0x00000044)
    [frm24]
    A - Base              (0x00000080)
    D - Run Length Encode (0x00000100) [frame type is read as frm32/needs confirmation]
    [frm32]
    D - Base              (0x00000100)

2 - 3 = padding

4  = file size (little endian, actual field size varies from 1-4 bytes)

16 = padding

file size = embedded image (encoded in rgb 565, can be RLE)
    * 565 algo:
        * RGB565 = (((red & 0xf8)<<8) + ((green & 0xfc)<<3) + (blue>>3))
        * RGB565 = (((RGB888&0xf80000)>>8) + ((RGB888&0xfc00)>>5) + ((RGB888&0xf8)>>3));
    * If RLE encoded, the first 4 bytes is a duplicate of the file size.

image height / 2 = list of 4-byte indices of the leftmost pixel of each row 
```