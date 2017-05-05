Welcome to the dist_hashdb wiki!

**dist_hashdb** is the next-generation hashdb tool for finding previously identified blocks of data.

**dist_hashdb** has been re-built to overcome slow build speed encountered when creating a database containing billions of hashes.  Specifically:

* The data store engine has been replaced with **RocksDB**, a log structured merge (LSM) architecture designed specifically for maximizing import speed.
* **dist_hashdb** supports HDFS and sharding so that in a networked environment, the data store all fits in memory without swapping.

**dist_hashdb** consists of programming interfaces and the **dist_hashdb** tool:

* The [[dist_hashdb Module]] manages the data store and provides the scan and import capabilities.
* The [[dist_hashdb Tool]] provides command-line interfaces to the library module.

