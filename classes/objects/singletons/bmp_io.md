# BmpIO

This class is responsible for all the IO operations that concern `*.bmp` images.

## Description

This class is built with the `Singleton` pattern, and as such, only one instance of it can exist at a time in the app. This instance can be accessed via the `getInstance()` method.

A given [`Image`](../image/image.md) is saved on disk via the `write(Image, String)` method. This method is nothing more than a wrapper for `ImageIo.write()`.

In order to read an image, the `read()` method initates this process by starting 2 threads, a [`Producer`](../runnables/producer.md) and a [`Consumer`](../runnables/consumer.md). The producer then reads the file bit by bit, and puts the data into a `BlockingQueue`. The consumer reads those bits and builds the bmp image in a [`BitmapImage`](../image/bitmap_image.md) object.

Being a class that extends `GenericJob`, the execution time is monitored in the `read()` method via the [`Timer`](timer.md) singleton.
