The **dist_hashdb** module provides several interfaces:

* `hashdb_manager_t` opens a DB manager and provides interfaces for scanning or importing hashes.
* `hash_record_t` contains information about a hash.
* `source_record_t` contains information about a source.
* `hasher_t` opens a file or buffer and provides hashes suitable for scanning or importing by `hashdb_manager_t`.
* `scan_stream_t` provides an input/output streaming interface for scanning.
* `timestamp_t` provides timestamps useful for timing analysis.
* Some miscellaneous interfaces are also available.

## `hashdb_manager_t`
### `hashdb_manager_t(hashdb_dir, mode, logtext)`
Open a database for scanning and or importing.
* `hashdb_dir` is the path to the database.
* `mode` is `rw` or `ro`.
* `logtext` is text to append to the log if mode is `rw`.

### `bool add_source_name(file_hash, repository_name, filename)`
Add file hash, repository name, and filename to source list.  If `true`, you should proceed to insert the source.  `false` indicates that this hash has already been inserted and that you should skip it.
* `file_hash` is the binary hash digest of the file.
* `repository_name` is a name you would like to attribute the source to, such as a case name.
* `filename` is the filename to attribute the source to, typically, the absolute path to the source file.

### `bool add_source_data(file_hash, file_size, file_type, count, zero_count, non_probative_count)`
Fill in source metadata for this source.  Use this after inserting all the source's block hashes because only then will you know the `zero_count` and `non_probative_count` values.
* `file_hash` is the binary hash digest of the file.
* `file_size` is size, in bytes.
* `file_type` is a label classifying the type of source file, currently not used.
* `count` is the total number of block hashes the source can have.
* `zero_count` is the number of block hashes not added because the data was all zeros.
* `non_probative_count` is the number of block hashes classified as being non-probative.


