# Generic Filter

A generic class for all subsequent filters to implement.  
This class is implemented to expand the unified structure defined in the [`IFilter`](i_filter.md) interface for all filters and to provide the ability to create lists of filters via polymorphism.

## Description

This `abstract class` extends the [`GenericJob`](../generic_job.md) class, so it describes a job for which performance will be monitored, and implements the [`IFilter`](i_filter.md) interface.

The only method inside provides the functionality to apply the `filter()` method while tracking performance. Similarly to all `GenericJobs`, a [`Timer`](../singletons/timer.md) is implemented to monitor execution time.
