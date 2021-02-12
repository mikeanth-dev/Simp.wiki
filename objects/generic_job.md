# Generic Job

A `GenericJob` is an abstract class that is implemented by any class that we want to monitor in terms of execution time and performance.

## Description

What this class provides is a unique identifier for each job, generated via `Math.random()` and a duration. As such, each `GenericJob` will be easily identifiable and will have the execution time monitored.  
The actual method by which the `duration` gets calculated is further implemented in subsequent nodes in the inheritance hierarchy.

## Classes that extend `GenericJob`

- [`GenericFilter`](filters/generic_filter.md)
- [`ArgParser`](singletons/arg_parser.md)
- [`BmpIO`](singletons/bmp_io.md)
- [`FilterBuilder`](singletons/filter_builder.md)
