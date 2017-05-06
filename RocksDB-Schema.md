**RocksDB** [rocksdb.org](rocksdb.org) has some particular provisions and constraints significant to the design of **dist_hash**:

* **RocksDB** is optimized for fast storage.
* **RocksDB** maintains DB integrity during writes across threads using its own locks.
* **RocksDB** does not maintain DB integrity during writes across processes or machines.  Different processes/machines must use their own DB.  One process must merge results.
* **RocksDB** achieves fast storage via its merge architecture.  A background thread is required for this.  Write amplification can occur if it cannot keep up.  Checks are available to observe status.
* **RocksDB** uses "column families" to store multiple tables in one database.  Although each table is managed in its own file, write integrity is preserved across the database.  Depending on design complexity and processing burden, **dist_hash** may not use this provision.
* **dist_hash** uses column families to enable sharding.
* Unlike **LMDB**, **RocksDB** Keys and values can be megabytes long.
* Unlike **LMDB**, **RocksDB** does not allow multimaps.  To keep keys unique, information in the data field must be appended to the key.  **RocksDB** provides range-scan, allowing detection of values within the range.  **hash_source store** uses this approach.

**dist_hash** stores source and hash information in the following tables:

* **source store** maps the first 8 bytes of the source hash to the source metadata which includes the full source hash value and all the (repository name, filename) pairs where this source came from.
* **hash_count store** maps hash values to count values.  Use this smaller store to scan for matches when only a match count is required.
* **hash_source store** maps hash values and the first 8 bytes of the source hash to the source sub-count.  Use this store when source information is additionally needed.

## Source Store
* key = first 8 bytes of the source file hash
* value = multiple fields:
  * `file_hash` The full file hash.
  * `size` The file size.
  * `type` A label indicating the type of file, currently not used.
  * `count` The count of block hashes that can be stored for the source, which will be more than the amount actually stored if the source contains blocks with all zero bytes.
  * `zero_count` The number of block hashes skipped because the block was all zeros.
  * `non_probative_count` The number of blocks marked as non-probative.
  * `names` A potentially very long list of (repository name, filename) pairs.

## hash_count store
* key = `block_hash`
* value = `count`

## hash_source store
* key = `block_hash` plus first 8 bytes of `file_hash`
* value = `sub_count`