We expect the **dist_hashdb** tool interface to be similar to the **hashdb** tool except for the following:

* `source_offset` information has been removed.
* Statistics about changes are different because the data store schema is different and because read-modify-write operations have been replaced with write operations without the need to read. 