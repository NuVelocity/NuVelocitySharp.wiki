## New Frame format
- Not to be confused with the initial `FRAME` format used only in the first version of Swarm.
- Not yet updated or synchronized with actual parsing code.

### Header

| Offset | Size   | Description                  | Value    |
|--------|--------|------------------------------|----------|
| 0x00   | 4      | Hot spot X                   |          |
| 0x04   | 4      | Hot spot Y                   |          |
| 0x08   | 1      | Embedded image is compressed | 0 or 1   |
| 0x09   | 1 or 4 | File size                    | \*0x01   |
| 0x0A   | 4      | Deflated file size           | \*       |
| 0x0E   | 4      | Inflated file size           | \*       |
| 0x12   | 2      | ZLIB header                  | \*0x78DA |

\* If compressed.

### Embedded image (not compressed)

- JPEG file.

### Alpha mask header (RLE, not compressed)

| Offset | Size | Description        | Value  |
|--------|------|--------------------|--------|
| 0x00   | 1    | ? Padding          | 0x00   |
| 0x01   | 4    | Inflated file size |        |
| 0x05   | 2    | ZLIB header        | 0x78DA |

### Alpha mask image (not compressed)

- There is only 1 layer representing the alpha channel for the embedded
  image.

- Follow the same algorithm below for obtaining the alpha value of each
  pixel.

### Embedded image (compressed)

- There are 4 “layers” representing each channel of RGBA.

- Each layer is a width \* height matrix.

- To get the color component of each pixel:

  - The value at column 1, row 1 is used as the “base component”.

  - For the succeeding cells, add the value of the previous cell to the
    current cell and apply integer wrap-around.

    - Example:

| **R:** | AD 19 00 00 00 00 00 E7 CE 19 6C 00 |
|--------|-------------------------------------|
| **M:** | AD C6 C6 C6 C6 C6 C6 AD 7B 94 00 00 |

- Special case: If we’re on column 1 and the value of the current cell
  is 0x00, copy the value of the cell on column 1, row n-1 given that n
  \> 1.

  - Example:

<table>
<colgroup>
<col style="width: 6%" />
<col style="width: 93%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>R:</strong></th>
<th><p>29 00 00 00 73</p>
<p>00 00 00 73 63</p>
<p>00 00 73 63 00</p>
<p>00 73 63 00 00</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>M:</strong></td>
<td><p>29 29 29 29 9C</p>
<p>29 29 29 9C FF</p>
<p>29 29 9C FF FF</p>
<p>29 9C FF FF FF</p></td>
</tr>
</tbody>
</table>

### Image dimensions (compressed)

| Offset | Size | Description |
|--------|------|-------------|
| 0x00   | 4    | Width       |
| 0x04   | 4    | Height      |


## Frame `frm`/`frm16`/`frm24`/`frm32` format
- Preliminary analysis, still subject to change.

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
2  = hot spot x
2  = hot spot y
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

(((image height / 2) * 2) * 4) = list of 4-byte indices of the leftmost and center pixel of each row until the middle row
```