# Chapter 6: Partitioning

- For very large datasets or very high query throughput, replication alone is not enough: the data must be broken up into **partitions** (also called **sharding**)
- Normally, each piece of data (each record, row or document) belongs to exactly one partition
- The main reason for partitioning is **scalability**: different partitions can be placed on different nodes, so a large dataset can be spread across many disks and the query load across many processors

## Partitioning and Replication

- Partitioning is usually combined with replication, so that copies of each partition are stored on multiple nodes for fault tolerance
- A node may store more than one partition
- With leader-based replication, each partition has one leader node, so a node may be the **leader** for some partitions and a **follower** for others

## Partitioning of Key-Value Data

- How do you decide which records to store on which nodes?
- The goal is to spread the data and the query load **evenly** across nodes. In theory, 10 nodes should then handle 10 times the data and 10 times the read and write throughput of a single node
- If the partitioning is unfair, so that some partitions have more data or queries than others, it is called **skewed**. Skew makes partitioning much less effective
- A partition with disproportionately high load is called a **hot spot**
- The simplest way to avoid hot spots is to assign records to nodes **randomly**
  - The big downside: when reading a particular item, you have no way of knowing which node it is on, so you have to query all nodes in parallel

### Partitioning by Key Range

- One way to partition is to assign a **continuous range of keys** (from some minimum to some maximum) to each partition, like the volumes of an encyclopedia
- If you know the boundaries between ranges, you can easily work out which partition holds a given key, and send the request straight to the right node
- The ranges are not necessarily evenly spaced, because the data itself may not be evenly distributed. The partition boundaries must **adapt to the data** to keep it even
  - Boundaries can be chosen manually by an administrator, or automatically by the database
  - Used by Bigtable, its open source equivalent HBase, RethinkDB, and MongoDB before version 2.4
- Within each partition, keys can be kept in **sorted order** (e.g. as SSTables or LSM-trees), which makes **range scans** efficient
  - The key can be treated as a concatenated index to fetch several related records in one query, e.g. all readings from a sensor network between 9:00 and 10:00 when the key is a timestamp
- **Downside**: certain access patterns lead to hot spots
  - If the key is a timestamp, partitions correspond to ranges of time (e.g. one partition per day). All **writes** for today go to the same partition, so that partition is overloaded while the others sit idle
  - To avoid this, use something other than the timestamp as the first element of the key, e.g. prefix each timestamp with the **sensor name**, so the partitioning is first by sensor and then by time
  - The write load is now spread more evenly across partitions, as long as many sensors are active at the same time
  - **Trade-off**: fetching the values of multiple sensors within a time range now requires a separate range query for each sensor

### Partitioning by Hash of Key

- Because of this risk of skew and hot spots, many distributed datastores use a **hash function** to determine the partition for a given key
- A good hash function takes skewed data and makes it **uniformly distributed**: even if two strings are very similar, their hashes are evenly spread across the range of numbers
- For partitioning, the hash function does not need to be cryptographically strong, e.g. Cassandra and MongoDB use MD5, and Voldemort uses the Fowler–Noll–Vo function
- The hash function must give the **same output for the same key in every process**
  - Some programming languages have built-in hash functions that are not suitable, e.g. Java's `Object.hashCode()` and Ruby's `Object#hash`, where the same key may have a different hash value in different processes
- Each partition is assigned a **range of hashes** (rather than a range of keys), and every key whose hash falls within a partition's range is stored in that partition
  - Partition boundaries can be evenly spaced, or chosen pseudorandomly (sometimes known as **consistent hashing**)
- **Downside**: we lose the ability to do efficient **range queries**. Keys that were once adjacent are now scattered across all the partitions, so their sort order is lost
  - In MongoDB, if hash-based sharding is enabled, any range query has to be sent to **all** partitions
  - Range queries on the primary key are not supported at all by Riak, Couchbase or Voldemort

#### Cassandra's Compromise

- Cassandra achieves a compromise between the two strategies using a **compound primary key** consisting of several columns
  - Only the **first part** of the key is hashed to determine the partition
  - The other columns are used as a concatenated index for **sorting** the data within the partition (in Cassandra's SSTables)
- A query therefore cannot range-scan over the first column of the key, but if it specifies a fixed value for the first column, it can perform an efficient range scan over the other columns
- This enables an elegant data model for **one-to-many relationships**
  - E.g. on a social media site, the primary key for updates could be `(user_id, update_timestamp)`
  - All updates by one user are stored in the same partition, sorted by timestamp, so you can efficiently retrieve all updates made by a particular user within some time interval
  - Different users may be stored on different partitions
