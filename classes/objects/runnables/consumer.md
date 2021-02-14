# Consumer Thread

This thread is implemented in order to consume a given bitmap image with the `Producer-Consumer` pattern.

## Description

> IMPORTANT NOTE: The referenced material for the bitmap file structure is found [here](http://www.medium.com/sysf/bits-to-bitmaps-a-simple-walkthrough-of-bmp-image-format-765dc6857393)

What the consumer thread does is that it reads what the producer thread puts into the `BlockingQueue` as long as it is not empty, and then parses the given bits in order to build a bitmap image.

The format of the Bitmap File is, in very simple terms, divided into 3 main sections:

- the Bmp header (bytes 1-14)
- the Dib Header (bytes 15-54)
- the Raw Pixel Data (bytes 55-EOF)

Each of those section is parsed into the appropriately named method: `readBmpHeader()`, `readDibHeader()` and `readRawPixelData()`.  
We won't go into too much detail, as these methods are basically a switch statement on the current byte index, in order to make out what attribute it represents.

What is of importance in this thread, are the three methods `FSM_State1()`, `FSM_State2()` and  `FSM_State3()`. What they do is that each of them parses an 8bit section of the 24bits that represent a pixel inside the Raw Pixel Data section. Inside this section, the color intensity for each channel of the pixel is represented on 8 bits, in reverse order (blue-green-red instead of red-green-blue).  
The `FSM_State1()` method creates a new [`Pixel`](https://github.com/mikeanth-dev/Simp/wiki/Pixel) object and sets the blue channel intensity on all 3 channels, the red and green one being overwritten in the next states.  
The `FSM_State2()` method overwrites the green channel intensity for the pixel created previously.  
The `FSM_State3()` method overwrites the red channel intensity for the pixel created in `FSM_State1()`.  
At this point, a complete pixel has been read from disk, and we can move on to the next one.  
> Note that the position of each pixel inside the image is calculated in `x` and `y` as coordonates inside a matrix.  
> The `increment()` function moves on to the next pixel, keeping in mind the image width and height.  

The `run()` method is what gets called when this thread runs. It basically reads values from the `BlockingQueue`, keeping track of how many values have been read so far, in order to know where in the bitmap file we are currently (the bmp header, the dib header or the raw pixel data).
