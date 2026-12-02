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

#### Dynamic Partitioning

- For databases that use **key range partitioning**, a fixed number of partitions with fixed boundaries would be very inconvenient: if you got the boundaries wrong, you could end up with all of the data in one partition and the others empty
  - Reconfiguring the partition boundaries manually would be very tedious
- So key range–partitioned databases such as HBase and RethinkDB create partitions **dynamically**
  - When a partition grows to exceed a configured size (on HBase, the default is **10 GB**), it is **split** into two partitions so that roughly half of the data ends up on each side
  - Conversely, if lots of data is deleted and a partition shrinks below some **lower** threshold, it can be **merged** with an adjacent partition
  - This is similar to what happens at the top level of a B-tree
- Each partition is assigned to one node, and each node can handle multiple partitions. After a large partition has been split, one of its halves can be transferred to another node to balance the load
- **Advantage**: the number of partitions **adapts to the total data volume**. With a small amount of data, a small number of partitions is enough, so overheads are small; with a huge amount of data, the size of each partition stays limited to a configurable maximum
- **Caveat**: an empty database starts off with a **single partition**, since there is no a priori information about where to draw the boundaries. While the dataset is small, all writes are processed by a single node while the others sit idle
  - To mitigate this, HBase and MongoDB allow an initial set of partitions to be configured on an empty database (**pre-splitting**). For key range partitioning, this requires knowing in advance what the key distribution will look like
- Dynamic partitioning is not only suitable for key range–partitioned data, but can equally be used with **hash-partitioned** data. MongoDB (since version 2.4) supports both, and splits partitions dynamically in either case

#### Partitioning Proportionally to Nodes

- With dynamic partitioning, the number of partitions is proportional to the **size of the dataset**. With a fixed number of partitions, the **size of each partition** is proportional to the size of the dataset. In both cases, the number of partitions is **independent of the number of nodes**
- A third option, used by Cassandra and Ketama, is to make the number of partitions proportional to the **number of nodes**, i.e. a **fixed number of partitions per node**
  - While the number of nodes stays the same, the size of each partition grows proportionally to the dataset size
  - When you increase the number of nodes, the partitions become **smaller** again
  - Since a larger data volume generally requires more nodes to store, this approach also keeps the size of each partition fairly **stable**
- When a new node joins the cluster, it randomly chooses a fixed number of existing partitions to **split**, takes ownership of one half of each split partition, and leaves the other half in place
  - The randomisation can produce unfair splits, but when averaged over a larger number of partitions (Cassandra uses 256 per node by default), the new node ends up taking a fair share of the load
- Picking partition boundaries randomly requires **hash-based partitioning**, so that boundaries can be picked from the range of numbers produced by the hash function. This approach corresponds most closely to the original definition of **consistent hashing**

### Operations: Automatic or Manual Rebalancing

- Does rebalancing happen **automatically** or **manually**? There is a gradient between the two
  - E.g. Couchbase, Riak and Voldemort **generate a suggested partition assignment** automatically, but require an **administrator to commit** it before it takes effect
- Fully automated rebalancing is convenient, because there is less operational work for normal maintenance, but it can be **unpredictable**
  - Rebalancing is an expensive operation: it requires rerouting requests and moving a large amount of data from one node to another. If not done carefully, it can **overload the network** or the nodes and harm the performance of other requests while it is in progress
- Automation is dangerous in combination with **automatic failure detection**, because it can lead to a **cascading failure**:
  - Say one node is overloaded and temporarily slow to respond to requests
  - The other nodes conclude that the overloaded node is dead, and automatically rebalance the cluster to move load away from it
  - This puts **additional load** on the overloaded node, the other nodes and the network, making the situation worse
- For this reason, it can be a good thing to have a **human in the loop** for rebalancing. It's slower than a fully automatic process, but it can help prevent operational surprises

## Request Routing

- Once the data is partitioned across multiple nodes, how does a client know **which node to connect to** when making a request (which IP address and port number to read or write a given key)?
  - As partitions are rebalanced, the assignment of partitions to nodes changes, so whoever makes the routing decision needs to stay on top of those changes
- This is an instance of a more general problem called **service discovery**, which isn't limited to databases: any software that is accessible over a network has it, especially if it aims for high availability
- At a high level, there are three approaches:
  1. Allow clients to contact **any node** (e.g. via a round-robin load balancer). If that node happens to own the partition, it handles the request directly; otherwise it **forwards** the request to the appropriate node, receives the reply and passes it on to the client
  2. Send all requests from clients to a **routing tier** first, which determines the node that should handle each request and forwards it. The routing tier doesn't handle any requests itself; it acts only as a **partition-aware load balancer**
  3. Require that clients be **aware of the partitioning** and the assignment of partitions to nodes, so a client can connect directly to the appropriate node without any intermediary
- In all cases, the key problem is: how does the component making the routing decision **learn about changes** in the assignment of partitions to nodes?
  - All participants must **agree**, otherwise requests would be sent to the wrong nodes and not handled correctly. There are protocols for achieving **consensus** in a distributed system, but they are hard to implement correctly (see Chapter 9)

### Coordination Services and Gossip

- Many distributed data systems rely on a separate **coordination service** such as **ZooKeeper** to keep track of this cluster metadata
  - Each node **registers** itself in ZooKeeper, and ZooKeeper maintains the **authoritative mapping** of partitions to nodes
  - Other actors, such as the routing tier or partition-aware clients, can **subscribe** to this information in ZooKeeper
  - Whenever a partition changes ownership, or a node is added or removed, ZooKeeper **notifies** the routing tier so it can keep its routing information up to date
- Examples:
  - LinkedIn's Espresso uses Helix (which relies on ZooKeeper) for cluster management, with a routing tier
  - HBase, SolrCloud and Kafka also use ZooKeeper to track partition assignment
  - MongoDB has a similar architecture, but relies on its own **config server** implementation and **mongos** daemons as the routing tier
- Cassandra and Riak take a different approach: they use a **gossip protocol** among the nodes to disseminate any changes in cluster state
  - Requests can be sent to **any node**, and that node forwards them to the appropriate node for the requested partition (approach 1)
  - This puts **more complexity** in the database nodes but **avoids the dependency** on an external coordination service
- Couchbase does not rebalance automatically, which simplifies the design. Normally it is configured with a routing tier called **moxi**, which learns about routing changes from the cluster nodes
- When using a routing tier or sending requests to a random node, clients still need to find the **IP addresses** to connect to. These change less often than the assignment of partitions to nodes, so it is often sufficient to use **DNS** for this

### Parallel Query Execution

- So far we have focused on very simple queries that read or write a **single key** (plus scatter/gather queries in the case of document-partitioned secondary indexes). This is about the level of access supported by most NoSQL distributed datastores
- **Massively parallel processing (MPP)** relational database products, often used for **analytics**, are much more sophisticated in the types of queries they support
  - A typical data warehouse query contains several **join, filtering, grouping and aggregation** operations
  - The MPP query optimiser breaks a complex query into a number of **execution stages and partitions**, many of which can be executed **in parallel** on different nodes of the cluster
- Queries that involve scanning over **large parts of the dataset** particularly benefit from such parallel execution
- Fast parallel execution of data warehouse queries is a specialised topic, covered further in Chapter 10

## Summary

- **Goal of partitioning**: spread the data and query load evenly across multiple machines, avoiding **hot spots** (nodes with disproportionately high load)
- Two main approaches to partitioning key-value data:
  - **Key range partitioning**: keys are sorted, and a partition owns all keys from some minimum up to some maximum. Efficient **range queries**, but a risk of hot spots if the application often accesses keys that are close together in sorted order. Partitions are typically rebalanced **dynamically** by splitting a range in two when it gets too big
  - **Hash partitioning**: a hash function is applied to each key, and a partition owns a range of hashes. This destroys key ordering, making range queries inefficient, but may **distribute load more evenly**. Commonly used with a **fixed number of partitions**, although dynamic partitioning can also be used
  - **Hybrid** approaches are possible, e.g. Cassandra's compound key: one part identifies the partition and the other part gives the sort order
- Two ways to partition **secondary indexes**:
  - **Document-partitioned (local) indexes**: the index is stored in the same partition as the primary key and value. Only one partition needs to be updated on write, but a read requires **scatter/gather** across all partitions
  - **Term-partitioned (global) indexes**: the index is partitioned separately, using the indexed values. An update to one document may touch several index partitions, but a read can be served from a **single partition**
- Three **rebalancing** strategies: a fixed number of partitions, dynamic partitioning, and partitioning proportionally to nodes. Avoid **hash mod N**
- Three approaches to **request routing**: contact any node and let it forward, a partition-aware routing tier, or partition-aware clients. Changes in partition assignment are tracked by a coordination service such as **ZooKeeper**, or by a **gossip** protocol
- By design, every partition operates mostly **independently**, which is what allows a partitioned database to scale to multiple machines. Writes that need to touch **several partitions** are much harder to reason about (what happens if the write succeeds on one partition but fails on another?), which is the subject of the following chapters
