Welcome to the dist_hashdb wiki!

**dist_hashdb** is the next-generation hashdb tool for finding previously identified blocks of data.

**dist_hashdb** has been re-engineered to overcome the slow build speed encountered when creating databases containing billions of hashes.  Specifically:

* The data store engine has been replaced with **RocksDB**, a log structured merge (LSM) architecture designed specifically for maximizing import speed.
* **dist_hashdb** supports HDFS and sharding so that in a networked environment, the data store fits in memory without the need for swapping.

**dist_hashdb** consists of programming interfaces and the **dist_hashdb** tool:

* The [[dist_hashdb Module]] manages the data store and provides the scan and import capabilities.  For example Apache Spark jobs can import and scan hashes using the **dist_hashdb** module's Java bindings.
* The [[dist_hashdb Tool]] provides command-line interfaces to the library module.

**dist_hashdb** is currently in the early phase of development and is not ready for use.