# Generic Filter

A generic class for all subsequent filters to implement.  
This class is implemented to expand the unified structure defined in the [`IFilter`](https://github.com/mikeanth-dev/Simp/wiki/IFilter) interface for all filters and to provide the ability to create lists of filters via polymorphism.

## Description

This `abstract class` extends the [`GenericJob`](https://github.com/mikeanth-dev/Simp/wiki/GenericJob) class, so it describes a job for which performance will be monitored, and implements the [`IFilter`](https://github.com/mikeanth-dev/Simp/wiki/IFilter) interface.

The only method inside provides the functionality to apply the `filter()` method while tracking performance. Similarly to all `GenericJobs`, a [`Timer`](https://github.com/mikeanth-dev/Simp/wiki/Timer)) is implemented to monitor execution time.
