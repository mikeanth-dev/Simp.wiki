# Producer Thread

This thread is implemented in order to consume a given bitmap image with the `Producer-Consumer` pattern.

## Description

The implementation is rather simple. The only method inside this class (besides the constructor), is `run()`. What it does, is that as long as the `BlockingQueue` is not full (an artificial limit of 100 elements is imposed), it keeps writing to it the bits it reads from the bmp file.
