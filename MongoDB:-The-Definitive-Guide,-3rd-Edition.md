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

# Querying

* `find()` returns a cursor that can be used to fetch batches of document 
* Empty query `{}` returns all documents. If `find()` is not given any query it defaults to the empty query.
* Multiple fields in a query are interpreted as **AND** statements
* The second argument of `find()` can be used to specify a subset of fields you want to query. `db.users.find({}, {"username" : 1, "email" : 1})` will return only the `username` and `email` fields. `db.users.find({}, {"username" : 0, "email" : 0})` will return **all the fields except for `username` and `email`**
**NB: `_id` is returned by default** but you can prevent that from happening by passing `{_id: 0}` on the second argument of `find`
* Query field values cannot reference other fields in the DB. However, this can be achieved by using the `$where` operation, which is not as performant as a simple query.

## Query conditionals

* `$lt`, `$lte`, `$gt`, and `$gte`. Example: `db.users.find({"age" : {"$gte" : 18, "$lte" : 30}})`
* `$ne` (not equal)

## OR queries
* `$in`: can be used to query a list of values for a given key: `db.raffle.find({"ticket_no" : {"$in" : [725, 542, 390, "ABC"]}})`
* the opposite of `$in` is `$nin`
* `$or`: is more general and flexible. It takes an array of criteria, and it can contain other conditionals: `db.raffle.find({"$or" : [{"ticket_no" : {"$in" : [725, 542, {"winner" : true}]})`

## $not
Can be applied to any other criteria and it will negate the check of that criteria: `db.users.find({"id_num" : {"$not" : {"$mod" : [5, 1]}}})`

## Regex
Use the `$regex` operator: `db.users.find({"name" : /joey?/i})`

## Querying arrays
Arrays in documents can be easily queried
```
> db.food.insertOne({"fruit" : ["apple", "banana", "peach"]})
> db.food.find({"fruit" : "banana"}) // will return the document inserted above
```
* `$all` can be used to specify multiple array elements to be matched: `db.food.find({fruit : {$all : ["apple", "banana"]}})` returns documents that have both "apple" and "banana" in the `fruit` array (element order inside array doesn't matter)

* the index syntax: `db.food.find({"fruit.2" : "peach"})` searches for "peach" on the index 2 of arrays

* `$size` can be used to filter based on array size. `$size` can't be combined with other operationals, like `$ge` for example.

* `$slice` can be used on the second argument of `find()` to return a sub-array: `db.blog.posts.findOne(criteria, {"comments" : {"$slice" : 10}})` will return the first 10 comments. `db.blog.posts.findOne(criteria, {"comments" : {"$slice" : [23, 10]}})` will return a subset of comments with 10 items starting on index 23 -> useful for pagination

* matching array element: `db.blog.posts.find({"comments.name" : "bob"}, {"comments.$" : 1})` will return **the first** comment made by "bob"

* `$elemMatch`can be used to apply criteria to each item of the array: `db.test.find({"x" : {"$elemMatch" : {"$gt" : 10, "$lt" : 20}})` would return documents where the "x" array had at least 1 element that is greater than 10 and lower than 20. As a contrast, this naive query `db.test.find({"x" : {"$gt" : 10, "$lt" : 20}})` would returnn documents where the "x" array had at least 1 item that is greater than 10 and at least one item that is lower than 20, **they could be different items**.

* `min()` and `max()` can be applied if the array field being queried is indexed: `db.test.find({"x" : {"$gt" : 10, "$lt" : 20}).min({"x" : 10}).max({"x" : 20})`

## Querying embedded documents

* query for embedded keys using dot notation: `db.people.find({"name.first" : "Joe", "name.last" : "Schmoe"})`
* use `$elemMatch` to query an object that is part of an array and apply multiple criteria to the same object: `db.blog.find({"comments" : {"$elemMatch" : {"author" : "joe", "score" : {"$gte" : 5}}}})`

## $where Queries

This is kind of the last resource. Use it when nothing else can be used. It allows us to run arbitrary Javascript code on our queries.

> The most common case for using "$where" is to compare the values for two keys in a document.

> "$where" queries should not be used unless strictly necessary: they are much slower than regular queries. Each document has to be converted from BSON to a JavaScript object and then run through the "$where" expression. Indexes cannot be used to satisfy a "$where", either. Hence, you should use "$where" only when there is no other way of doing the query. You can cut down on the penalty by using other query filters in combination with "$where". If possible, an index will be used to filter based on the non-$where clauses; the "$where" expression will be used only to fine-tune the results.

## Cursors

On the shell, if you don’t assign the result of `find()` into a variable, MongoDB will automatically iterate over the first few results and output them. 

Use `hasNext()` and `next()` to iterate over elements:

```
> while (cursor.hasNext()) {
...     obj = cursor.next();
...     // do stuff
... }
```

Also, the curse class implements Javascript's iterator interface, so `forEach` can also be used:
```
> var cursor = db.people.find();
> cursor.forEach(function(x) {
...     print(x.name);
... });
```

> When you call find, the shell does not query the database immediately. It waits until you start requesting results to send the query, which allows you to chain additional options onto a query before it is performed.

```
> var cursor = db.foo.find().sort({"x" : 1}).limit(1).skip(10); // query is not yet sent to DB
> cursor.hasNext() // query is sent to DB. First 100 items (or 4MB or results, whatever is smaller) are eagerly fetched.
```

### Limits, Skips and Sorts

`limit` and `skip` can be used for pagination: `db.users.find().limit(10).skip(20)`.

`sort` can be used to sort results by any number of fields in ASC (1) or DESC(-1) order: `db.c.find().sort({username : 1, age : -1})`

**NB: large skips are not very performant.** Often, pagination can be done without having to use `skip`: use the field that is being used to sort the list, get the value of that field for the last element on the current page, use that value as a query filter to fetch next page.

### Advanced query options

Advanced query options can be passed using the `._addSpecial` function: `db.foo.find()._addSpecial('$showDiskLoc',true)`

### Closing cursors
> There are a couple of conditions that can cause the death (and subsequent cleanup) of a cursor. First, when a cursor finishes iterating through the matching results, it will clean itself up. Another way is that, when a cursor goes out of scope on the client side, the drivers send the database a special message to let it know that it can kill that cursor. Finally, even if the user hasn’t iterated through all the results and the cursor is still in scope, after 10 minutes of inactivity, a database cursor will automatically “die.” This way, if a client crashes or is buggy, MongoDB will not be left with thousands of open cursors.

### Database commands

Example: `db.runCommand({"drop" : "test"});`
