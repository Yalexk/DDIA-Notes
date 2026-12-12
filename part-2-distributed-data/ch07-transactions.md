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
