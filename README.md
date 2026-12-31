# Shared_Tag_CPP_Libraries

Code shared by the OpenEPaperLink tag firmwares written in C++: drawing (text, bitmaps, QR codes, stored and
compressed images), zlib decompression, the GFX fonts, built-in bitmaps, MD5 and the OEPL1 tag protocol helpers.
Each firmware includes this repository as a submodule (usually as `common/`) and supplies the display driver and the
flash access.

| used by | what it uses |
|---|---|
| [Tag_FW_nRF52811](https://github.com/OpenEPaperLink/Tag_FW_nRF52811) (Solum M3), OEPL2 | drawing, compression, fonts, QR codes |
| [Tag_FW_88MZ100](https://github.com/OpenEPaperLink/Tag_FW_88MZ100), OEPL2 | drawing (with `ENABLE_OEPLFS`: images and fonts from its file system), compression, fonts, QR codes |
| [Tag_FW_EFR32xG22](https://github.com/OpenEPaperLink/Tag_FW_EFR32xG22) | fonts, bitmaps, QR codes, uzlib, MD5 (it has its own copy of the drawing code) |

Changes here reach every firmware at its next submodule update: build the others too before pushing (see
[CHANGELOG.md](CHANGELOG.md)).

## Drawing (drawing.cpp, drawing.h)

Nothing is drawn into a frame buffer: a screen is a list of **draw items** (text, bitmaps, QR codes, images), and the
display driver asks for the screen **one line at a time**:

```cpp
// build the screen
fontrender fr(&FreeSansBold18pt7b);
fr.epdPrintf(10, 10, COLOR_BLACK, rotation::ROTATE_0, "Battery %d mV", mv);
addQR(200, 20, 3, 4, "OEPL2:%s", mac);
addBufferedImage(x, y, COLOR_RED, rotation::ROTATE_0, bitmap, DRAW_NORMAL);  // copied: the caller keeps its bitmap

// the driver, for each line of the display and each colour plane c (0 black, 1 red, 2 yellow on BWRY panels)
memset(line, 0, epd->effectiveXRes / 8);
drawItem::renderDrawLine(line, y, c);
// ... send the line ...
drawItem::flushDrawItems();  // when the screen is done: the items and their buffers are freed
```

- **The list holds `DRAWITEM_LIST_SIZE` (24) items.** An item that doesn't fit is dropped, and freed with its buffer
  (`addToList()` returns false). A screen with many small parts (ticks, short labels) should combine them into one
  bitmap.
- **A line is `epd->effectiveXRes / 8` bytes**, MSB first, and items are clipped to it: an item drawn across the lines
  that sticks out at either end draws the part on the line; one drawn along the lines that starts left of the line
  (a negative x) draws nothing. Rows outside the screen are simply never asked for.
- **Rotation and panel direction:** `setRotation()` turns `ROTATE_0/90/180/270` and the panel's
  `epd->drawDirectionRight` into an item direction (along the display's lines or across them) and two mirror flags.
  Items drawn across the lines (rotated text, everything on a sideways panel) are read a column at a time.
- **Colours:** `COLOR_BLACK` and `COLOR_RED` (plane 1); `COLOR_YELLOW`/`COLOR_DUAL` (2) is the third plane where the
  driver has one. `DRAW_INVERTED` (a mask) clears pixels instead of setting them.
- **Stored images:** `drawImageAtAddress()`/`drawAddImage()` read an image from the tag's flash through the
  firmware's `eepromRead()`: raw 1 or 2 bpp, or zlib-compressed (`DATATYPE_IMG_ZLIB`), unpacked line by line with one
  `decompress` stream per bit plane. Unpacking only goes forward: a driver that asks for lines out of order makes the
  stream start over.
- **With `ENABLE_OEPLFS`** (the 88MZ100): images (`addFSImage`, `addCompressedFSImage`) and fonts come from the
  firmware's file system.

## Compression (compression.cpp, uzlib/)

`decompress` unpacks a zlib stream from flash (`openFromFlash`) or, with `ENABLE_OEPLFS`, from a file, with a
window of at most the size the stream's header asks for. `getBlock()`/`readByte()` read at an offset in the
unpacked data; going back restarts the stream.

## Other parts

- `fonts/`: Adafruit GFX fonts (FreeSans and others), `bitmaps.h`: built-in icons and pictures.
- `QRCode/`: QR code generation (used by `addQR`).
- `md5.c`: MD5. `oepl-protocol.cpp`: the OEPL1 tag protocol (OEPL1 firmwares only). `eeprom_struct.h`: the OEPL1
  stored-image header.
