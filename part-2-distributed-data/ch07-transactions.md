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

## Weak Isolation Levels

- Concurrency issues only arise when one transaction reads data that another transaction is modifying at the same time, or when two transactions concurrently try to modify the same data
- They are hard to find during testing, because they depend on unlucky timing
- Databases try to hide concurrency issues from application developers through **transaction isolation**
- **Serializable isolation** means the database guarantees that the result is the same as if the transactions had run serially (one at a time), even though in reality they may have run concurrently
- Serializable isolation comes at a cost to performance, so many databases use weaker isolation levels instead
- Weaker isolation levels protect against some concurrency issues but not all, which can lead to several subtle bugs

### Read Committed

- The most basic level of transaction isolation is **read committed**, which makes two guarantees:
  - When reading from the database, you will only see data that has been committed (no **dirty reads**)
  - When writing to the database, you will only overwrite data that has been committed (no **dirty writes**)

#### No Dirty Reads

- If one transaction can see writes made by another transaction that hasn't committed yet, that is called a **dirty read**
- Transactions running at the read committed isolation level must prevent dirty reads
- If a transaction updates several objects, preventing dirty reads stops another transaction from seeing only some of the updated values
- If a transaction is aborted, any writes it made are rolled back. Preventing dirty reads stops another transaction from seeing values that are later rolled back, i.e. data that was never committed

#### No Dirty Writes

- What happens if two transactions concurrently write to the same object? It is normally assumed that the later write overwrites the earlier one
- But what if the earlier write is part of a transaction that hasn't committed yet, so the later write overwrites an uncommitted value? That is called a **dirty write**
- Transactions running at the read committed isolation level must prevent dirty writes, usually by delaying the second write until the first transaction has committed or aborted
- **Concurrency problems this avoids**: if a transaction updates several objects, two concurrent writes can interleave so that some objects end up with values from the first transaction and others with values from the second. Preventing dirty writes avoids this bad outcome
- **However**, read committed does not prevent all race conditions: in particular it doesn't prevent the **lost update** problem, e.g. two concurrent counter increments, where the second write happens after the first transaction has already committed and so isn't a dirty write at all

#### Implementing Read Committed

- Read committed is a very popular isolation level, and the default in many databases
- Dirty writes are usually prevented with **row-level locks**: when a transaction wants to modify a particular object, it must first acquire a lock on that object, and it holds the lock until the transaction commits or aborts
  - Only one transaction can hold the lock for a given object, so any other transaction wanting to write it must wait
- One option for preventing dirty reads is to use the same lock for reads, but in practice this doesn't work well
  - A long-running write transaction can force many read-only transactions to wait, which harms their response time and is bad for operability
- Instead, most databases prevent dirty reads by remembering both the old committed value and the new value set by the transaction holding the write lock
  - While the write transaction is still in progress, other transactions reading the object are given the old committed value
  - Once the write commits, readers see the new value

### Snapshot Isolation and Repeatable Read

- There are still several concurrency issues that can occur with read committed isolation, e.g. a transaction can see different parts of the database at different points in time
- E.g. Alice has $1,000 split equally across two accounts, and $100 is being transferred from account 2 to account 1. If she reads account 1 before the money arrives ($500) and account 2 after it has left ($400), $100 appears to be missing
  - If she refreshes a moment later, the correct balances will appear
- This is called a **non-repeatable read** or **read skew**
- There are cases where this temporary inconsistency is a problem:
  - **Backups**: backing up a large database can take several hours, and writes are still being made while it's happening. Some parts of the backup can end up with older data than others, and if you restore from that backup, inconsistencies like the missing money become permanent
  - **Analytical queries**: queries that scan large parts of the database can take a long time, and can return nonsensical results if they see different parts of the database at different points in time
- **Snapshot isolation**, also known as **multi-version concurrency control (MVCC)**, is the most common solution to this issue
  - Each transaction reads from a **consistent snapshot** of the database, i.e. all the data that was committed when the transaction started
  - This is helpful for long-running read-only queries, as they only see data frozen at a particular point in time

#### Implementing Snapshot Isolation

- Snapshot isolation is a popular feature implemented by many databases
- Implementations typically use write locks to prevent dirty writes, but reads don't require any locks
- A key principle is that **readers never block writers, and writers never block readers**
- Snapshot isolation is known as a **multi-version** technique, because the database may need to keep several committed versions of an object, as different in-progress transactions may need to see it at different points in time
  - Preventing dirty reads, by contrast, needs at most two versions of an object: the committed one, and the overwritten-but-not-yet-committed one
- How it's implemented in PostgreSQL:
  - Each row has a `created by` field, containing the ID of the transaction that inserted it, and a `deleted by` field, which is initially empty
  - If a transaction deletes a row, the row isn't removed straight away. Instead it is marked for deletion by setting `deleted by` to that transaction's ID
  - Later, a garbage collection process removes the row, once it's certain that no transaction can still access it
  - An update is internally translated into a delete and a create: the old version is marked as deleted by the transaction, and a new version is marked as created by it

![Snapshot isolation implemented with multi-version objects](../images/ch07/snapshot-isolation-mvcc.png)

*Transaction 12 still reads a balance of 500 from account 2, because the version with a balance of 400 was created by the later transaction 13.*

#### Visibility Rules for Observing a Consistent Snapshot

- Transaction IDs are used to determine which objects a transaction can see and which are invisible to it
- The database can present a consistent snapshot by enforcing these visibility rules:
  - At the start of the transaction, the database makes a list of all other transactions currently in progress. Their writes are ignored, even if they later commit
  - Any writes made by aborted transactions are ignored
  - Any writes made by later transactions (with a higher ID) are ignored, regardless of whether they have committed
  - All other writes are visible to the application
- In summary, an object is visible if both of these are true:
  - The transaction that created it had already committed when the reader's transaction started
  - It isn't marked for deletion, or the transaction that deleted it had not yet committed when the reader's transaction started
- By never updating values in place, and creating a new version for every change instead, the database can provide consistent snapshots with only a small overhead

#### Indexes and Snapshot Isolation

- How do indexes work in a multi-version database?
- One option is to have the index point to all versions of an object, and have index queries filter out any versions that aren't visible to the current transaction
  - In practice, many implementation details determine the performance of MVCC
- Another approach, used by e.g. CouchDB, is **append-only/copy-on-write B-trees**, which create a new copy of each modified page instead of overwriting it
  - Parent pages, up to the root, are also copied and updated to point to the new versions of their child pages
  - Any pages not affected by the write remain the same
  - Every write transaction (or batch of transactions) creates a new root, and each root is a consistent snapshot of the database at the point in time it was created
  - **Downside**: this approach also requires a background process for compaction and garbage collection

#### Repeatable Read and Naming Confusion

- Some databases refer to snapshot isolation as **repeatable read**
- The SQL standard doesn't include snapshot isolation, because it hadn't been invented yet when the standard's isolation levels were defined
- Unfortunately, the SQL standard's definition of isolation levels is flawed, because it is ambiguous and imprecise
- As a result, nobody really knows what repeatable read means

### Preventing Lost Updates

- The guarantees of read committed and snapshot isolation discussed so far have been primarily about what a read-only transaction can see when there are concurrent writes
- Dirty writes are only one of the problems that can occur when transactions write concurrently. Another is the **lost update** problem
- A lost update can occur when two transactions concurrently perform a **read-modify-write cycle** (read a value, modify it, write it back). One of the modifications can be lost, because the second write doesn't include the first modification
  - This is also known as the later write **clobbering** the earlier write
- It can occur in a variety of scenarios:
  - Incrementing a counter or updating an account balance
  - Making a change to a complex value, e.g. parsing a JSON document, modifying it, then writing back the whole document
  - Two users editing a wiki page at the same time, where each save sends the entire page and overwrites whatever is currently in the database
- Various solutions have been developed, since lost updates are a common problem

#### Atomic Write Operations

- Many databases provide **atomic update operations**, which avoid the need for read-modify-write cycles in application code
- They are usually implemented by taking an **exclusive lock** on the object when it is read, so no other transaction can read it until the update has been applied. This is also called **cursor stability**
- Object-relational mapping (ORM) frameworks make it easy to accidentally write code that performs unsafe read-modify-write cycles instead of using the database's atomic operations, which can cause subtle bugs

#### Explicit Locking

- Another option is for the application to explicitly lock the objects that are going to be updated, then perform a read-modify-write cycle
  - Any other transaction that tries to concurrently read the same object has to wait until the first cycle has completed
- E.g. a multiplayer game where several players can move the same piece:
  - Atomic operations may not be sufficient, as the application also needs to ensure that a move is valid, which involves game logic that can't sensibly be implemented as a database query
  - Instead, the application can lock the piece, check the move is valid, then update its position. The lock prevents two players from moving the same piece concurrently
- **Downside**: you need to think carefully about the application logic, as it's easy to forget a necessary lock somewhere and introduce a race condition

#### Automatically Detecting Lost Updates

- Atomic operations and locks prevent lost updates by forcing read-modify-write cycles to happen sequentially
- Another method is to allow them to execute in parallel. If the transaction manager detects a lost update, it aborts the transaction, which must then retry its read-modify-write cycle
- An advantage is that databases can perform this check efficiently in conjunction with snapshot isolation

#### Compare-and-Set

- Databases that don't provide transactions sometimes provide an atomic **compare-and-set** operation
  - If the value hasn't changed since you last read it, the update is applied
  - If it has changed, the update has no effect, so you need to check whether it took effect and retry the read-modify-write cycle if necessary
- If the database allows the `WHERE` clause to read from an old snapshot, this may not prevent lost updates, because the condition may be true even though another concurrent write is occurring
  - Check that the database's compare-and-set operation is safe before relying on it

#### Conflict Resolution and Replication

- Additional steps are needed to prevent lost updates in replicated databases, as they have copies of the data on multiple nodes, which can potentially be modified concurrently
- Locks and compare-and-set assume there is a single up-to-date copy of the data
  - Databases with multi-leader or leaderless replication usually allow concurrent writes and replicate them asynchronously, so they can't guarantee this, and these techniques don't apply
- A common approach is to allow concurrent writes to create several conflicting versions of a value (**siblings**), and use application code or special data structures to resolve and merge them afterwards
- Atomic operations can work well in a replicated context, especially if they are **commutative** (they can be applied in a different order on different replicas and still give the same result)
- In contrast, the **last write wins (LWW)** conflict resolution method is prone to lost updates, but it is the default in many replicated databases

### Preventing Write Skew and Phantoms

- Dirty writes and lost updates are race conditions that can occur when two transactions concurrently write to the same object
- There are still several other types of race conditions which can occur between concurrent writes
- E.g. a hospital requires that at least one doctor must always be on call:
  - Two doctors are on call, and both try to go off call at the same time
  - Each transaction first checks that at least two doctors are on call. Under snapshot isolation both checks return 2, so both go ahead
  - Now there are zero doctors on call, which violates the requirement
- This anomaly is called **write skew**

#### Characterizing Write Skew

- Write skew is not a dirty write or a lost update, since the two transactions are modifying different objects
- It's less obvious that this is a race condition, but if the transactions had run one after another, the second doctor would have been prevented from going off call
- Write skew can be thought of as a generalisation of lost update: two transactions read the same objects, then update some of those objects
  - Each may update different objects. If they update the same object, it's a dirty write or lost update instead, depending on the timing
- While there are various ways to prevent lost updates, the options for write skew are more limited:
  - Atomic single-object operations don't help, as multiple objects are involved
  - Automatically detecting lost updates doesn't help either, as it doesn't detect write skew. Automatically preventing write skew requires true serializable isolation
  - Some constraints can be enforced by the database, but constraints involving multiple objects can be quite tricky, and most databases don't have built-in support for them
  - If you can't use serializable isolation, the next best option is probably to explicitly lock the rows the transaction depends on

#### More Examples of Write Skew

- There are many examples where write skew can occur:
  - **Meeting room booking**: snapshot isolation can't prevent conflicting bookings if they are inserted concurrently
  - **Multiplayer game**: a lock can prevent lost updates (two players moving the same piece), but it doesn't prevent two different pieces from being moved to the same position
  - **Claiming a username**: two users concurrently check that the same name is free, then both create an account with it
  - **Double spending**: two spending items are inserted concurrently, and together make the balance negative, without either transaction noticing the other

#### Phantoms Causing Write Skew

- All of the examples follow a similar pattern, although the steps can occur in a different order:
  1. A `SELECT` query checks whether a requirement is satisfied, by searching for rows that match a condition
  2. Depending on the result, the application chooses whether to continue
  3. If the application goes ahead, it makes a write (`INSERT`, `UPDATE` or `DELETE`) and commits the transaction
  4. If you repeated the `SELECT` from step 1, you would now get a different result, because the write changed which rows match the condition
- Whether locking the rows returned in step 1 (`SELECT FOR UPDATE`) helps depends on whether those rows exist:
  - In the doctors example, the row modified in step 3 was one of the rows returned in step 1, so locking those rows prevents the write skew
  - The other examples check for the **absence** of rows matching a condition, and the write then adds a matching row. If the query doesn't return any rows, there is nothing to attach the locks to
- When a write in one transaction changes the result of a search query in another transaction, this is called a **phantom**
- Snapshot isolation avoids phantoms in read-only queries, but in read-write transactions, phantoms can lead to write skew

#### Materializing Conflicts

- The problem with phantoms is that there is no object to attach the locks to, so what if we artificially introduce a lock object?
- E.g. in the meeting room booking system, you can create a table containing a row for every combination of room and time period
  - Transactions that want to book a room lock the rows for the desired room and time period
  - After acquiring the locks, the transaction checks for overlapping bookings and inserts the new one
- This approach is called **materializing conflicts**, because it turns a phantom into a lock conflict on concrete rows which exist in the database
- **Downside**: it can be hard and error-prone to work out how to materialize conflicts, which is why it is usually considered a last resort. A serializable isolation level is preferable in most cases
