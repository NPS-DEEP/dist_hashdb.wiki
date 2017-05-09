Welcome to the dist_hashdb wiki!

**dist_hashdb** is the next-generation hashdb tool for finding previously identified blocks of data.

**dist_hashdb** has been re-engineered to overcome the slow build speed encountered when creating databases containing billions of hashes.  Here is a summary of changes:

* The data store engine is replaced with **RocksDB**, a log structured merge (LSM) architecture designed specifically for maximizing import speed.
* All `source_offset` fields are removed.  These fields added bulk to the database and were still incomplete for long source offset lists which must be truncated.  Source offset information may be regenerated from source files using the `hasher_t` interface in the **dist_hashdb** library.
* The `k_entropy` and `block_label` fields will remain.  Although they can be recreated by the hasher during scan, they can be accessed during general database analysis.
* The data storage will continue to use source IDs.  An option is to store the first 8 bytes of the source hash in order to not have to perform the source ID lookup.  If one billion sources are used, the probability of a source collision is 2^64/1 billion = 1 in 18 billion.  If the average source ID takes 4 bytes, then the cost in storage increases from 4 to 8 bytes per source stored.
* The database schema and the library interfaces are changed to reduce look-ups during write.  Change is also required because **RocksDB** does not provide multi-map storage; it over-writes existing keys instead.  To compensate, we add data fields to keys and we use read-modify-write "merge" operations.  See [[RocksDB Schema]].
* Although **RocksDB** is designed to be effective on one node where DB size exceeds memory size, **RocksDB** supports HDFS storage.  This means read-only scanning can be performed in a networked environment such as in an Apache Spark cluster.

The **dist_hashdb** distribution consists of the **dist_hashdb** library module and the **dist_hashdb** tool:

* The [[dist_hashdb Module]] manages the data store and provides the scan and import capabilities.  For example Apache Spark jobs can import and scan hashes using the **dist_hashdb** module's Java bindings.
* The [[dist_hashdb Tool]] provides command-line interfaces to the library module.

**dist_hashdb** is currently in the early phase of development and is not ready for use.