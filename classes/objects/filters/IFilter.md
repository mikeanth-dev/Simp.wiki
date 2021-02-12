# IFilter

This interface provides a unified structure for all other filters that are implemented inside the `filters` directory.

## Description

This interface describes all the functionality we want out of the filter.  
In summary, all we really care about is that the filter can `filter()` an image, that it can be `applied()` (filter + monitor performance, see [`GenericFilter`](https://github.com/mikeanth-dev/Simp/wiki/GenericFilter)), and that it can be described.

> The describe method is mostly used for the interactive session ran by [`FilterBuilder`](https://github.com/mikeanth-dev/Simp/wiki/FilterBuilder)
