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

## Basic operations
* insert
* update / updateMany
* find / findOne
* delete / deleteMany

NB: empty query `{}` means "all documents", similar to SQL statement without where condition. Example: `db.users.removeMany({})` will remove all documents on the users collection

## Basic data types
MongoDB's data types are similar to JSON datatypes
### JSON Data types
JSON has only 6 data types: null, boolean, numeric, string, array, and object.
* There's no Date type
* There's only 1 number type

### MongoDB adds support for more data types

* JSON ones: null, boolean, numeric (The shell defaults to using 64-bit floating point numbers), string, array, and object.
* Integers: `NumberInt("3"); NumberLong("3");`
* date: `new Date()`. Dates in the database are just stored as milliseconds since the epoch, they have no timezone information.
* regular expressions: can be used in queries `{"x" : /foobar/i}`
* embedded document: like objects `{"x" : {"foo" : "bar"}}`
* object id: An object id is a 12-byte ID for documents `{"x" : ObjectId()}`
* binary: can't be manipulated from the shell 
* code: arbitrary Javascript `{"x" : function() { /* ... */ }}`

### _id
Every document needs an `_id` field, if none is defined during the `insert` operation, MongoDB will assign one for you with of type `ObjectId` with an auto generated value. 
MongoDB uses ObjectId instead of a simple sequential key because it is hard to synchronise sequential keys across all nodes of a distributed system
> ObjectIds use 12 bytes of storage, which gives them a string representation that is 24 hexadecimal digits: 2 digits for each byte

Parts of an ObjectId

* Timestamp (4 bytes): can be used to infer the date/time when the document was inserted. Allow for pretty good sorting by create date; makes up a good index
* Machine (3 bytes): based on the hostname of the machine
* PID (2 bytes): to support multiple MongoDB processes running on the same machine
* Increment(3 bytes): Allows for up to 16,777,216 documents inserted per second per process

Example of id generated on my computer: `5d27af72b3a9f8e2bf3bbcf3`

# Operations
## insertOne and insertMany

* `insert()` is also supported, although is sort of legacy 

* documents can't be larger than 16MB

### insertMany
* MongoDB currently doesn't support messages/queries bigger than 48MB
* options: `ordered: true` to ensure insert order (at the expense of potentially worse performance). Ordered is the default
* if an error occurs while inserting one of the documents. If `ordered: true`: MongoDB will stop there and will not try to insert any more items. If `ordered: false`: MongoDB will continue inserting items.

## deleteOne, deleteMany and drop

* `delete()` is also supported, although is sort of legacy 

* `deleteOne()` will delete the first document that MongoDB finds. Which document is found first depend on several factors: order of inclusion, indexes, updates made to documents, etc.

* `drop()` is similar to `deleteMany({})`. `drop()` will remove the entire collection, including indexes.

## updateOne, updateMany and replaceOne

### replaceOne
Replaces the whole document. Common use case: find the document, update the returning object, call `replaceOne` filtering by `_id` and passing the updated object on the 2nd parameter.
* If the object passed on the 2nd parameter doesn't have an `_id` field, MongoDB will assign it a new one, and the original document will be removed

### Atomic update operators
Used with `updateOne` and `updateMany`
* `$inc`: increment (or decrement) a numeric value by a certain amount, or create the new field, if it doesn't already exists
* `$set`: set new value to or create new field if it doesn't already exists
* `$unset`: remove field

Array operators:
* `$push`: adds elements to the end of array, or create the array if it doesn't already exists
* `$each`: allows pushing multiple elements to an array at once
```
db.stock.ticker.updateOne({"_id" : "GOOGL"}, {"$push" : {"hourly" : {"$each" : [562.776, 562.790, 559.123]}}})
```
* `$slice`: allows pushing while limiting the total size of the array
```
db.movies.updateOne({"genre" : "{"$push" : {"top10" : {"$each" : ["Nightmare on Elm Street", "Saw"], "$slice" : -10}}})
```
* `$sort`: sorts the array
```
> db.movies.updateOne({"genre" : "horror"},
... {"$push" : {"top10" : {"$each" : [{"name" : "Nightmare on Elm Street",
...                                    "rating" : 6.6},
...                                   {"name" : "Saw", "rating" : 4.3}],
...                        "$slice" : -10,
...                        "$sort" : {"rating" : -1}}}})
```
* `$ne` and `$addToSet`: can be used to add an element only if it doesn't exist yet
* `$pop`: removes an item from the top or bottom of the array
* `$pull`: removes multiple items based on a 

**Upstert**
it is not an operator, but rather an option to the `updateXXX` operations

Update or insert a new document
* The insert operation will use the filter object as a based and apply the update object on top of that
* `$setOnInsert` can be used in conjunction with `upsert` to set a value only if the document is being inserted, but not if it's being updated

**Save**
is a shell helper that will create a new document or update an existing one (if the object passed to the function contains an `_id` value)

* `findOneAndUpdate`, `findOneAndDelete`, `findOneAndReplace`: performance change operations and return the affected document at the same time.