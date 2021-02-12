# Generic Job

A `GenericJob` is an abstract class that is implemented by any class that we want to monitor in terms of execution time and performance.

## Description

What this class provides is a unique identifier for each job, generated via `Math.random()` and a duration. As such, each `GenericJob` will be easily identifiable and will have the execution time monitored.  
The actual method by which the `duration` gets calculated is further implemented in subsequent nodes in the inheritance hierarchy.

## Classes that extend `GenericJob`

- [`GenericFilter`](https://github.com/mikeanth-dev/Simp/wiki/GenericFilter)
- [`ArgParser`](https://github.com/mikeanth-dev/Simp/wiki/ArgParser)
- [`BmpIO`](https://github.com/mikeanth-dev/Simp/wiki/BmpIO)
- [`FilterBuilder`](https://github.com/mikeanth-dev/Simp/wiki/FilterBuilder)
