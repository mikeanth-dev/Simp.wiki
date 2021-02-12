# Image

A class that encapsulates all the data associated to an image.
What an image stores is the width and height of the image and the [`Pixel`](https://github.com/mikeanth-dev/Simp/wiki/Pixel) matrix.

## Description

There isn't much going on with this class. There are `getters` and `setters` for the fields, as they are `protected`, with the added functionality of getting/setting an individual [`Pixel`](https://github.com/mikeanth-dev/Simp/wiki/Pixel) inside the pixel matrix with `getPixelAt(...)` and `setPixelAt(...)`.

We can either construct an image by giving it the raw pixels in matrix format with `Image(final Pixel[][] pixels)` or by giving it the path to an image on disk `Image(final String path)`.

Other than that, there is only a conversion method to get a `BufferedImage`.
