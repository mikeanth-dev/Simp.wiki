# App architecture | a quick overview

Initially, the `ArgParser` singleton handles the CLI arguments given, and, assuming valid values were provided, the `FilterBuilder` kicks in and takes the user in an interactive session where it builds a queue of `GenericFilters` that will sequentially be applied to the image parsed by `BmpIO`.  
At the end of the execution, the processed image is saved to disk via `BmpIo` and the execution times monitored with `Timer` and `GenericJob` are then printed on the console to assess performance.

The queue of `GenericFilters` uses polymorphism to store all kinds of filters (see the filters section in the [table of contents](../Home.md)).
