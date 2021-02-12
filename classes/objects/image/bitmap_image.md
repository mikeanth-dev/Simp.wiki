# Bitmap Image

A class that encapsulates an [`Image`](image.md) with all the extra data found in the headers of a bitmap file.

## Description

This class simply stores the values found in the Bmp Header and Dib Header, as documented [here](medium.com/sysf/bits-to-bitmaps-a-simple-walkthrough-of-bmp-image-format-765dc6857393). Other than that, it extends [`Image`](image.md), so it has a [`Pixel`](pixel.md) matrix within.

There isn't anything else to add here. There are aprropriately named getters and setters, and that's it. No extra functionality is implemented.
