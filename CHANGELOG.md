# Changelog

Changes that reach the firmwares using this library. Newest first.

## 2026-12-31

- **Built-in compressed images use two streams** (b245524, from the 88MZ100 work, until now on the branch
  `fix-compressed-fs-image`): `addCompressedFSImage()` stored a single `decompress` pointer while drawing and cleanup
  expect one stream per bit plane, so any compressed image from the file system crashed. Now in main: the nRF52811
  and the 88MZ100 firmwares use the same commit again.
- **Drawing fixes from a code review** (cdb795b):
  - A mirrored item used row `height` and column `width`: one past its bitmap (read, and with both mirrors reversed
    in place), and its first row or column was never drawn. Now `height - 1` / `width - 1`, in every path. Mirrored
    or rotated items can move by one pixel.
  - A mirrored row was reversed in the item's own bitmap and not back: a line drawn twice (a driver with two
    controllers, a partial refresh) came out unmirrored the second time. It is reversed into a scratch row now.
  - Items are clipped to the line and the screen; `checkBounds()` no longer wraps (it was a `uint8_t`) when an item
    starts past the end of the line; an item at a negative position draws nothing instead of writing before the line.
  - `type` and the position of a `drawItem` start defined, and a compressed item deleted before its streams were
    opened frees nothing.
- **Faster drawing across the display's lines** (d7b0440): `getYLine()` walked a pointer down the column instead of
  working out an address and a bit for every pixel. Same pixels (checked against the old code on 346k random cases).
- **A full draw list frees the item** (a67131a): `addToList()` returned false and every caller let go of the item, so
  its buffer leaked until a restart. On an nRF52811 a screen with more than 24 items left no memory for an image
  transfer.

Tested on hardware: the nRF52811 (4.3" and 7.5" M3: status, pairing, diagnostics and test screens) and the 88MZ100
(4.2": its picture and the diagnostics screen).
