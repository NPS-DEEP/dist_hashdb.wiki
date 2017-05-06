Welcome to the dist_hashdb wiki!

**dist_hashdb** is the next-generation hashdb tool for finding previously identified blocks of data.

**dist_hashdb** has been re-engineered to overcome the slow build speed encountered when creating databases containing billions of hashes.  Here is a summary of changes:

* The data store engine is replaced with **RocksDB**, a log structured merge (LSM) architecture designed specifically for maximizing import speed.
* All `source_offset` fields are removed.  These fields added bulk to the database and were still incomplete for long source offset lists which must be truncated.  Source offset information may be regenerated from source files using the `hasher_t` interface in the **dist_hashdb** library.
* The `k_entropy` and `block_label` fields previously stored with each block hash has been removed.  These fields are provided by new hasher `hasher_t` used by both import and hash operations.
* Data storage for source IDs and mapping sources to source IDs is discontinued.  Instead, the first 8 bytes of the source hash is used.  If one billion sources are used, the probability of a source collision is 2^64/1 billion = 1 in 18 billion.  If the average source ID takes 4 bytes, then the cost in storage increases from 4 to 8 bytes per source stored.
* The database schema and the library interfaces are changed to remove the need for read-modify-write cycles.  Change is also required because **RocksDB** does not provide multi-map storage; it over-writes existing keys instead.  See [[RocksDB Schema]].
* Because **dist_hashdb** supports sharding and because **RocksDB** supports HDFS, **dist_hashdb** can be used in a networked environment where the data store fits in memory without the need for swapping.
* Although **RocksDB** data stores take more space than the previous **LMDB** data stores, we expect significant improvement when used in a distributed infrastructure.

The **dist_hashdb** distribution consists of the **dist_hashdb** library module and the **dist_hashdb** tool:

* The [[dist_hashdb Module]] manages the data store and provides the scan and import capabilities.  For example Apache Spark jobs can import and scan hashes using the **dist_hashdb** module's Java bindings.
* The [[dist_hashdb Tool]] provides command-line interfaces to the library module.

**dist_hashdb** is currently in the early phase of development and is not ready for use.