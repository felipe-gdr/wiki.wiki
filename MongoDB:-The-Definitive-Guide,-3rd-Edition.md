> The best way to summarize the MongoDB project (...) is through its main focus-to create a full-featured data store that is scalable, flexible, and fast.

# Basics
MongoDB is a document-oriented database. Another common type of NoSQL DB is key-value based. Document oriented is slightly more structured than key-value.

MongoDB, and NoSQL in general, was created to solve the modern problem of large amount of data

> MongoDB was designed to scale out. The document-oriented data model makes it easier to split data across multiple servers
**Why?**
> MongoDB automatically takes care of balancing data and load across a cluster, redistributing documents automatically and routing reads and writes to the correct machines

## Features
### Indexing
> MongoDB supports generic secondary indexes and provides unique, compound, geospatial, and full-text indexing capabilities as well. Secondary indexes on hierarchical structures such as nested documents and arrays are also supported
### Aggregation
> Aggregation pipelines allow you to build complex analytics engines by processing data through a series of relatively simple stages on the server side and with the full advantage of database optimizations.
### Special collection and index types
* Time to live (TTL) collections -> for data that should expire at a certain time
* Partial indexes -> indexes that are applied only to documents that match a criteria. This increases efficiency
### File storage

## "Missing" features (when compared to RDBS)
* multirow transactions
* complex joins (MongoDB has limited support to joins via the `$lookup` aggregation
Those missing features are result of deliberate architectural decisions made to optimise efficiency in a distributed system

## Performance is important
> Performance is a driving objective for MongoDB which has shaped much of its design. It uses opportunistic locking in it’s WiredTiger storage engine to maximize concurrency and throughput. It uses as much of RAM as it can as its cache and attempts to automatically choose the correct indexes for queries. In short, almost every aspect of MongoDB was designed to maintain high performance.
Some responsibilities that are traditionally performed by RDBSs were transferred to developers, all in the name of performance