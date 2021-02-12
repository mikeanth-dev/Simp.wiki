# Timer

This class handles keeping track of execution times for `GenericJob` objects.

## Description

It stores the start and end times in `HashMap`s, by linking the `GenericJob` unique ID to the time in milliseconds at which it either started or ended.

The `startJob(String identifier)` method adds an entry to the `jobStart` hashmap with the key being the given identifier, and the stored value being the current time in millis. Similarly, the `endJob(String identifier)` does the exact same thing, but it stores the time in the `jobEnd` hashmap.

> Note that the `endJob()` method is private, and as such cannot be accessed from outisde the class

The `stopJob(String identifier)` method is the one that is actually used to stop a job. What it does is that it calls `endJob(identifier)` in order to finish the job, it calculates the duration via `getJobDuration()` and then it deletes the entry from both hashmaps via `deleteJobRecord(identifier)`. The calculated furation is then returned.

The `getJobDuration()` method simply calculates `jobEnd` - `jobStart` for a given identifier.

The `deleteJobRecord()` method removes the given identifier from both the hashmaps.
