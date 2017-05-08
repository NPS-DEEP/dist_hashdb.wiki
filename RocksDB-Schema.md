**RocksDB** [rocksdb.org](rocksdb.org) has some particular provisions and constraints significant to the design of **dist_hash**:

* **RocksDB** is optimized for fast storage on one node where size of data is greater than size of memory.
* **RocksDB** maintains DB integrity during writes across threads using its own locks.
* **RocksDB** does not maintain DB integrity during writes across processes or machines.  Different processes/machines must use their own DB.  To merge them to one, one process is required.
* **RocksDB** achieves fast storage via its merge architecture.  A background thread is required for this.  Write amplification can occur if it cannot keep up.  Checks are available to observe status.
* **RocksDB** uses "column families" to store multiple tables in one database.  Although each table is managed in its own file, write integrity is preserved across the database.  Depending on design complexity and processing burden, **dist_hash** may not use this provision.
* **dist_hash** uses column families to wrap tables under one DB.
* Unlike **LMDB**, **RocksDB** Keys and values can be megabytes long.
* Unlike **LMDB**, **RocksDB** does not allow multimaps.  To keep keys unique, information in the data field must be appended to the key.  **RocksDB** provides range-scan, allowing detection of values within the range.  **hash_source store** uses this approach.
* **RocksDB** architecture employs multiple optimization techniques including levels and Bloom filters.

# **dist_hash** tables
**dist_hash** stores source and hash information in several tables:

## Source Data Store
**source data store** maps the first 8 bytes of the source file hash to the source metadata.

* key = first 8 bytes of the source file hash
* value = source metadata, multiple fields:
  * `file_hash` The full file hash.
  * `size` The file size.
  * `type` A label indicating the type of file, currently not used.
  * `count` The count of block hashes that can be stored for the source, which will be more than the amount actually stored if the source contains blocks with all zero bytes.
  * `zero_count` The number of block hashes skipped because the block was all zeros.
  * `non_probative_count` The number of blocks marked as non-probative.

Interfaces:

* `bool add(1'st 8 bytes file hash)`
  Locked method to secure file hash and know it is new.
* `set(1'st 8 bytes file hash, <source metadata>)`
  Add source metadata to added file hash.  Use merge to log unexpected change request.
* `data = get(1'st 8 bytes file hash)`
  Get data.

## Source Name Store
Stores all (repository name, filename) tuples associated with each source.

* key = 1'st 8 bytes file hash + repository name + filename
* value = null

Interfaces:

* `add(1'st 8 bytes file hash, repository name, filename)`
  Add the (repository name, filename) tuple.
* `names[] = get(1'st 8 bytes file hash, max)`
  Get up to max (repository name, filename) tuples associated with this file hash.

## Hash Data Store
Stores entropy, block label, and count metadata associated with a hash.

* key = block hash
* value = count

Interfaces:

* `merge(block hash, (entropy, label, count))`
  Add the block hash, increment count if already there.
* `(entropy, label, count) = get(block hash)`
  Get metadata about the block hash, count=0 if not present.

## Hash Source Store
Stores source sub_count values from each source for a hash.

* key = 1'st 8 bytes block hash + 1'st 8 bytes file hash
* value = sub_count

Interfaces:

* `merge(1'st 8 bytes block hash, 1'st 8 bytes file hash, sub_count)`
  Add the record, increment sub_count if already there.
* `[(1'st 8 bytes file hash, sub_count)] = get(1'st 8 bytes block hash, max)`
  Get up to max (file_hash, sub_count) tuples.  Use source stores to obtain complete source information from file_hash.
