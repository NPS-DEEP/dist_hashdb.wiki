The **dist_hashdb** module provides several interfaces:

* `hashdb_manager_t` opens a DB manager and provides interfaces for scanning or importing hashes.
* `scan_hash_t` contains scanned information about a hash.
* `scan_source_t` contains scanned information about a source.
* `hasher_t` opens a file or buffer and provides hashes suitable for scanning or importing by `hashdb_manager_t`.
* `hasher_block_t` contains block information from hashing the next block.
* `scan_stream_t` provides an input/output streaming interface for scanning.
* `timestamp_t` provides timestamps useful for timing analysis.
* Other miscellaneous interfaces are also available.

The **dist_hashdb** module is different from the **hashdb** module in several ways:

* `source_offset` fields are removed to simplify storage.
* Hashing functions have been removed from the scanners and have been moved into their own `hasher_t` object.  Hashes now come from the hasher for both scanning and ingesting.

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

### `bool add_hash(block_hash, file_hash, sub_count)`
Add this block hash.  Does nothing and returns `false` if `file_hash` does not exist.
* `block_hash` is the binary hash digest of the block to add.
* `file_hash` is the binary hash digest of the file.
* `sub_count` is the count of times this block hash is present in the source.  `sub_count` is cumulative, so you may use `1` multiple times.  Do not add hashes for sources that have already been added or count will be off.

### `scan_hash_t scan_hash(block_hash, max_source_sub_counts)`
Returns a `scan_hash_t` match record for this block hash, which will be empty if the block hash is not in the database.

### `size_t scan_hash_count(block_hash)`
Returns the number of matches across all sources that are in the database for this block hash, zero for no matches.

### `scan_source_t scan_source(file_hash, max_names)`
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

## `hasher_t`
**MAY NOT IMPLEMENT HASHER_T**

The hasher interface provides hash data from a file or buffer suitable for scan or import.  Call `next()` to obtain hashes until the input is depleted.
### `hasher_t(filename, block_size, step_size, skip_calculations)`
Open a hasher to obtain hashes calculated from the given file.

* `filename` The file to generate hashes from.
* `block_size` The block size to calculate hashes from.
* `step_size` The interval to calculate hashes along.
* `skip_calculations` Set to `true` to skip calculating `k_entropy` and `label` values.

### `hasher_t(buffer, buffer_size, block_size, step_size, skip_calculations)`
Open a hasher to obtain hashes calculated from the given buffer.  

### `hasher_block_t next()`
Return the next block from the hasher.  Return empty `hasher_block_t` when done.

### Fields
`hasher_t` contains the following fields:

* `file_hash` The binary hash of the source file or buffer.
* `file_size` The size of the file or buffer.
* `count` The potential total number of hashes that may be returned.  Blocks with all zero bytes are skipped.
* `zero_count` The number of blocks skipped because they were full of zeros.
* `non_probative_count` The number of hashes returned that were classified as containing non-probative data.

Note that count fields are not final until `next()` is done.

## `hasher_block_t`
**MAY NOT IMPLEMENT HASHER_BLOCK_T**

The hasher returns this record for each hash generated, or "" fields when done.  Fields:

* `offset` The offset to the hash.
* `hash` The binary hash.
* `k_entropy` is the entropy of the block times 1,000.  Divide this integer by 1,000 for entropy.
* `label` A non-probative marker, if any, or "" if none.

## `scan_stream_t`
This provides a streaming I/O scanner interface.  Interfaces include:

* `put(unscanned_data)` to fill the stream with data to scan
* `get(scanned_data)` to retrieve match data.
* `empty()` to determine that the scan stream is empty.

## `timestamp_t`
Provides timesamp interfaces:

* `timestamp_t()`
* `stamp(name)`

## Other miscellaneous interfaces
Other miscellaneous interfaces include:

* `version()` returns the dist_hashdb version number
* `create_hashdb(hashdb_dir, block_size, num_shards)` creates a database with settings:
  * `hashdb_dir` The path to the new database.
  * `block_size` The block size to expect, or 0 for any.
  * `num_shards` The number of shards to split the database across.
* `string read_media(media_image_file, media_offset, count)` reads raw bytes from the media image file from the potentially recursive offset.
* `string read_media(media_image_file, offset, count)` reads raw bytes from the media image file from the offset.
