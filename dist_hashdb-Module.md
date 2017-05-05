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
Fill in source metadata for this source.  Use this after inserting all the source's block hashes because only then will you know the `zero_count` and `non_probative_count` values.  Does nothing and returns `false` if `file_hash` does not exist.
* `file_hash` is the binary hash digest of the file.
* `file_size` is size, in bytes.
* `file_type` is a label classifying the type of source file, currently not used.
* `count` is the total number of block hashes the source can have.
* `zero_count` is the number of block hashes not added because the data was all zeros.
* `non_probative_count` is the number of block hashes classified as being non-probative.

### `bool add_hash(block_hash, k_entropy, block_label, file_hash, sub_count)`
Add this block hash.  Does nothing and returns `false` if `file_hash` does not exist.
* `block_hash` is the binary hash digest of the block to add.
* `k_entropy` is the entropy of the block times 1,000.  Divide this integer by 1,000 for entropy.
* `block_label` is text classifying the block as non-probative.
* `file_hash` is the binary hash digest of the file.
* `sub_count` is the count of times this block hash is present in the source.  `sub_count` is cumulative, so you may use `1` multiple times.  Do not add hashes for sources that have already been added or count will be off.

### `scan_hash_t scan_hash(block_hash)`
Returns a `scan_hash_t` match record for this block hash, which will be empty if the block hash is not in the database.

### `size_t scan_hash_count(block_hash)`
Returns the number of matches across all sources that are in the database for this block hash, zero for no matches.

### `scan_source_t scan_source(file_hash)`
Returns a `scan_source_t` match record for this source, which will be empty if the source file hash is not in the database.

### `block_hash first_hash()`
Returns the first block hash in the database.

### `block_hash next_hash(block_hash)`
Returns the next block hash else "" if at end.

### `file_hash first_source()`
Returns the first source file hash in the database.

### `file_hash next_source(file_hash)`
Returns the next source file hash else "" if at end.

## `scan_hash_t`
This record is returned by a block hash scan.  Fields are:

* `k_entropy`
* `block_label`
* `count`
* `source_sub_counts_t` which is an array of (source file hash, source sub_count) pairs.

## `scan_source_t`
This record is returned by a source file hash scan.  Fields are:

* `file_size`
* `file_type`
* `count`
* `zero_count`
* `non_probative_count`
* `source_names_t` which is an array of (repository name, filename) pairs.
