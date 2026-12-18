# Chapter 7: Transactions

- **Transactions** are a way to group several reads and writes together into a single logical unit, to make the system more reliable
- Conceptually, all the reads and writes in a transaction are executed as one operation: either the whole transaction succeeds (**commit**) or it fails (**abort** / **rollback**)
- Transactions simplify the programming model for applications accessing a database
- By using transactions, the application can ignore certain error scenarios, because the database takes care of them. These are known as **safety guarantees**

## The Slippery Concept of a Transaction

- Almost all relational databases, and some non-relational ones, support transactions
- As NoSQL databases gained popularity, they introduced new data models with replication and partitioning, and many abandoned transactions or made them much weaker
- There is a popular belief that transactions are bad for scalability and that large-scale systems must abandon them. Database vendors argue the opposite, that transactions are essential for serious applications
  - Both views are exaggerated: transactions have advantages and limitations (**trade-off**)

### The Meaning of ACID

- The safety guarantees of transactions are summarised by the acronym **ACID**: **Atomicity**, **Consistency**, **Isolation** and **Durability**
- In practice, one database's implementation of ACID is not the same as another's

#### Atomicity

- In general, **atomic** refers to something that cannot be broken down into smaller parts
- In multithreaded programming, an atomic operation means another thread cannot see the half-finished result of the operation
- ACID atomicity instead describes what happens when a client wants to make several writes, but a fault occurs after some of the writes have been processed
  - e.g. a process crash, a network interruption, a full disk or a violated integrity constraint
- Without atomicity, it's hard to know which changes have taken effect and which haven't
  - The application could try again, but that could lead to duplicate writes
- If a transaction can't be completed because of a fault, it is **aborted** and the database discards any writes it had made so far, so the application can safely retry

#### Consistency

- In ACID, **consistency** refers to the application's notion of the database being in a good state
- The core idea is that there are certain statements about the data that must always be true
- In practice, it is the application which defines valid or invalid data

#### Isolation

- Most databases are used by several clients at the same time, which can result in **race conditions**
- **Isolation** in ACID means concurrently executing transactions can't interfere with each other
- Each transaction should be able to act as if it is the only transaction running on the database: the result should be the same as if they had run **serially** (one after another)
- **Serializable isolation** is rarely used in practice, as it comes at a cost to performance

#### Durability

- **Durability** is the promise that once a transaction has committed, the data it has written will not be forgotten, even if there is a hardware fault or the database crashes
- On a single-node database, this means the data has been written to non-volatile storage (e.g. disk or SSD), usually together with a **write-ahead log**
- On a replicated database, this means the data has been copied to some number of nodes, and the database waits for this before reporting the commit as successful
- In practice, perfect durability does not exist

### Single-Object and Multi-Object Operations

- To recap, atomicity and isolation describe what the database should do when a client makes several writes within the same transaction
  - **Atomicity**: if an error occurs partway through a sequence of writes, the transaction should be aborted and the writes made up to that point discarded
  - **Isolation**: concurrently running transactions shouldn't interfere with each other, e.g. if one transaction makes several writes, another transaction should see either all of them or none of them
- **Multi-object transactions** are needed when several objects (rows, documents, records) must be kept in sync
  - E.g. an email application that stores the emails in a mailbox and also keeps a separate counter of unread emails
  - If a user sees a new unread message in their mailbox but the counter still shows zero, they have seen the inserted email but not the counter update, i.e. a halfway state of another transaction. Isolation would prevent this by ensuring the user sees both writes or neither
  - If an error occurs partway through the transaction (e.g. the counter update fails), the mailbox and counter could get out of sync. Atomicity prevents this: the transaction is aborted and the inserted email is rolled back
- Multi-object transactions need some way of determining which reads and writes belong to the same transaction
  - In relational databases this is typically based on the client's TCP connection to the database server: on a given connection, everything between a `BEGIN TRANSACTION` and a `COMMIT` statement is part of the same transaction
- Many non-relational databases don't have a way of grouping operations together like this
  - Even if they offer a multi-object API (e.g. a multi-put), some writes could succeed while others fail, leaving the database in a partially updated state

#### Single-Object Writes

- Atomicity and isolation also apply when a single object is changed
- E.g. writing a 20 KB JSON document to a database:
  - If the network connection is interrupted after the first 10 KB have been sent, does the database store the incomplete 10 KB fragment?
  - If the database crashes partway through overwriting the previous value, do you end up with the old and new values spliced together?
  - If another client reads the document while the write is in progress, will it see a partially updated value?
- Almost all storage engines aim to provide atomicity and isolation at the level of a single object (e.g. a key-value pair) on one node
  - Atomicity can be implemented using a log for crash recovery
  - Isolation can be implemented using a lock on each object, allowing only one thread to access it at a time
- Some databases also provide more complex atomic operations, such as an **increment** (which removes the need for a read-modify-write cycle) and **compare-and-set** (which only allows a write if the value hasn't been concurrently changed by someone else)
  - These are useful because they prevent lost updates when several clients write to the same object concurrently
  - However, they aren't transactions in the usual sense, because a transaction is a mechanism for grouping multiple operations on multiple objects into one unit

#### The Need for Multi-Object Transactions

- Many distributed datastores have abandoned multi-object transactions, because they are difficult to implement across partitions and can get in the way when very high availability or performance is needed
  - However, there is nothing that fundamentally prevents transactions in a distributed database
- Could we just use a key-value data model with single-object operations only?
  - It can work in some cases, but in many cases writes to several different objects need to be coordinated:
  - In a relational model, a row in one table often refers to a row in another via a foreign key (similarly, edges in a graph model refer to vertices). Multi-object transactions ensure these references remain valid when several records that refer to each other are inserted
  - In a document model, data that needs updating together is often in the same document, so it's treated as a single object. But document databases without joins encourage denormalisation, so updating denormalised information can mean updating several documents in one go. Transactions prevent them from going out of sync
  - In a database with secondary indexes, the indexes also need to be updated whenever a value changes. From a transaction's point of view the indexes are separate objects, so without isolation a record could appear in one index but not in another
- These applications can be implemented without transactions, but error handling is much more complicated without atomicity, and the lack of isolation can cause concurrency problems

#### Handling Errors and Aborts

- A key feature of a transaction is that it can be aborted and safely retried if an error occurs
- ACID databases follow the philosophy that if the database is in danger of violating its guarantee of atomicity, isolation or durability, it would rather abandon the transaction entirely than allow it to stay half-finished
- Not all systems follow this philosophy, e.g. datastores with leaderless replication do as much as they can and don't undo work that has already been done if they hit an error, so it's the application's responsibility to recover
- Retrying an aborted transaction is a simple and effective error handling mechanism, but it isn't perfect:
  - If the transaction actually succeeded but the network failed while the server was acknowledging the commit to the client, the client thinks it failed, and retrying causes the transaction to be performed twice, unless there is an application-level deduplication mechanism
  - If the error is due to overload, retrying the transaction makes the problem worse. To avoid this feedback cycle, limit the number of retries, use **exponential backoff**, and handle overload-related errors differently from other errors
  - Retrying is only worth it for **transient errors**, e.g. a deadlock, an isolation violation, a temporary network interruption or a failover. Retrying after a permanent error (e.g. a constraint violation) is pointless
  - If the transaction also has side effects outside the database, those side effects may happen even if the transaction is aborted, e.g. sending an email shouldn't be repeated on every retry. Making several different systems commit or abort together requires something like **two-phase commit**
  - If the client process fails while retrying, any data it was trying to write to the database is lost
