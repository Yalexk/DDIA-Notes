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

### Skewed Workloads and Relieving Hot Spots

- Hashing a key **reduces** hot spots but can't avoid them entirely: in the extreme case where all reads and writes are for the **same key**, every request is still routed to the same partition
  - E.g. a celebrity on a social media site with millions of followers: one action can cause a storm of activity on a single key (the celebrity's user ID, or the ID of the action people are commenting on)
- Today, most data systems **cannot automatically compensate** for such a highly skewed workload, so it is the **application's** responsibility to reduce the skew
- A simple technique: add a **random number** to the beginning or end of a very hot key, e.g. a random two-digit decimal number splits the writes across **100 different keys**, which can then go to different partitions
- **Trade-off**: reads now have to do extra work, reading the data from all 100 keys and combining it
  - It only makes sense to do this for the small number of hot keys, so you also need **bookkeeping** to keep track of which keys are being split

## Partitioning and Secondary Indexes

- The partitioning schemes so far rely on a **key-value** data model: if records are only ever accessed by their primary key, the key determines the partition and requests can be routed straight to it
- **Secondary indexes** make this more complicated: they usually don't identify a record uniquely, but are a way of **searching for occurrences of a particular value**, e.g. find all cars whose colour is red
- Secondary indexes are the bread and butter of relational databases and common in document databases, but many key-value stores (e.g. HBase, Voldemort) avoid them because of the added complexity
- The problem is that secondary indexes **don't map neatly to partitions**. There are two main approaches: **document-based** partitioning and **term-based** partitioning

### Partitioning Secondary Indexes by Document

- E.g. a website for selling used cars, where each listing has a unique **document ID** and the database is partitioned by that ID (IDs 0–499 in partition 0, 500–999 in partition 1, etc.), with secondary indexes on `colour` and `make`
- Each partition is completely separate and maintains **its own secondary indexes**, covering only the documents in that partition
- Whenever you add, remove or update a document, you only need to deal with the **one partition** that contains that document ID. For this reason a document-partitioned index is also known as a **local index**
- **Downside**: reads are expensive. Nothing guarantees that all red cars are in the same partition, so a search by secondary index must be sent to **every** partition and the results combined
  - This is known as **scatter/gather**
  - Even if the partitions are queried in parallel, scatter/gather is prone to **tail latency amplification**: the query is only as fast as the slowest partition
- Nonetheless it is widely used: MongoDB, Riak, Cassandra, Elasticsearch, SolrCloud and VoltDB all use document-partitioned secondary indexes
  - Vendors recommend structuring the partitioning so that secondary index queries can be served from a single partition, but this isn't always possible, especially when one query uses several secondary indexes (e.g. filtering by colour **and** make)

### Partitioning Secondary Indexes by Term

- Instead of each partition having its own local index, we can construct a **global index** that covers the data in **all** partitions
- A global index can't be stored on one node (it would become a bottleneck and defeat the purpose of partitioning), so it must **also be partitioned**, but differently from the primary key index
  - E.g. the entry `colour:red` holds the IDs of red cars from **all** data partitions. The index itself is partitioned by the term: colours starting with a–r go in index partition 0 and colours starting with s–z in index partition 1
- This is called **term-partitioned**, because the term we're looking for determines the partition of the index
  - The index can be partitioned by the term itself (useful for **range scans**, e.g. on a numeric property like price) or by a **hash** of the term (gives a more even load)
- **Advantage**: reads are more efficient. Rather than doing scatter/gather over all partitions, a client only needs to query the partition containing the term it wants
- **Downside**: writes are slower and more complicated, because a write to a **single document** may now affect **multiple partitions** of the index (every term in the document might be on a different partition, on a different node)
  - Keeping the index always up to date would require a **distributed transaction** across all the affected partitions, which not all databases support
  - In practice, updates to global secondary indexes are often **asynchronous**: if you read the index shortly after a write, the change may not be reflected yet (e.g. DynamoDB's global secondary indexes are normally updated within a fraction of a second, but may take longer during faults)

## Rebalancing Partitions

- Over time, things change in a database:
  - Query **throughput** increases, so you add more CPUs to handle the load
  - The **dataset size** increases, so you add more disks and RAM to store it
  - A machine **fails**, and other machines need to take over its responsibilities
- All of these call for data and requests to be moved from one node to another. This process of moving load from one node in the cluster to another is called **rebalancing**
- Rebalancing is usually expected to meet some minimum requirements:
  - After rebalancing, the load (data storage, read and write requests) should be **shared fairly** between the nodes
  - While rebalancing is happening, the database should **continue accepting reads and writes**
  - **No more data than necessary** should be moved between nodes, to make rebalancing fast and minimise the network and disk I/O load

### Strategies for Rebalancing

#### How Not to Do It: Hash Mod N

- When partitioning by hash, we divided the possible hashes into **ranges** and assigned each range to a partition. Why not just use **mod** (`%`), e.g. `hash(key) % 10` to pick one of 10 nodes?
- The problem is that if the number of nodes **N changes**, **most** keys have to be moved from one node to another
  - E.g. if `hash(key) = 123456`: with 10 nodes it goes on node 6, with 11 nodes it moves to node 3, and with 12 nodes it moves to node 0
- Such frequent moves make rebalancing excessively expensive. We need an approach that doesn't move data around more than necessary

#### Fixed Number of Partitions

- A simple solution: create **many more partitions than there are nodes**, and assign several partitions to each node
  - E.g. a database on 10 nodes may be split into 1,000 partitions from the outset, so that roughly 100 partitions are assigned to each node
- If a node is **added** to the cluster, it can **steal** a few partitions from every existing node until partitions are fairly distributed again. If a node is **removed**, the reverse happens
- Only **entire partitions** are moved between nodes. The number of partitions and the assignment of keys to partitions don't change; the only thing that changes is the **assignment of partitions to nodes**
  - The reassignment isn't immediate, since transferring a large amount of data takes time, so the **old assignment** keeps serving reads and writes while the transfer is in progress
- You can also account for **mismatched hardware**: assigning more partitions to more powerful nodes makes them take a greater share of the load
- Used in Riak, Elasticsearch, Couchbase and Voldemort
- The number of partitions is usually **fixed when the database is first set up** and not changed afterwards, so it must be chosen **high enough** to accommodate future growth
- But each partition also has **management overhead**, so it's counterproductive to choose too high a number
- Choosing the right number is hard if the total dataset size is highly variable: each partition holds a fixed fraction of the total data, so partition size **grows with the dataset**
  - If partitions are very **large**, rebalancing and recovery from node failures become expensive
  - If partitions are too **small**, they incur too much overhead
