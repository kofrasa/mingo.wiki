### Query(criteria [,projection])
Creates a `Mingo.Query` object with the given query criteria
- `test(obj)` Returns true if the object passes the query criteria, otherwise false.
- `find(collection [,projection])` Performs a query on a collection and returns a `Cursor` object.
- `remove(collection)` Remove matching documents from the collection and return the remainder
- `stream()` Return a `Stream` to filter and transform JSON objects from a _NodeJs_ readable stream. Use via [mingo-stream](https://www.npmjs.com/package/mingo-stream)

### Aggregator(expressions)
Creates a `Aggregator` object with a collection of aggregation pipeline expressions
- `run(sequence [,query])` Apply the pipeline operations over the sequence
- `stream(sequence [,query])` Returns an iterator object for processing pipeline results lazily. `>= v2.1.0`

### Cursor(collection, query [,projection])
Creates a `Cursor` object which holds the result of applying the query over the collection
- `all()` Returns all the matched documents in a cursor as a collection.
- ~`first()` Returns the first documents in a cursor.~ removed in `2.1.0`
- ~`last()` Returns the last document in a cursor~ removed in `2.1.0`
- `count()` Returns a count of the documents in a cursor. Exhausts cursor
- `limit(n)` Constrains the size of a cursor's result set.
- `skip(n)` Returns a cursor that begins returning results only after passing or skipping a number of documents.
- `sort(modifier)` Returns results ordered according to a sort specification.
- `next()` Returns the next document in a cursor.
- `hasNext()` Returns true if the cursor has documents and can be iterated.
- ~`max(expression)` Specifies an exclusive upper index bound for a cursor.~
- ~`min(expression)` Specifies an inclusive lower index bound for a cursor.~
- `map(callback)` Applies a function to each document in a cursor and collects the return values in an array.
- `forEach(callback)` Applies a JavaScript function for every document in a cursor.

### Stream(query [,options]) - _NodeJS only_
A Transform stream that can be piped from/to any readable/writable JSON stream.
This is available as a separate library [mingo-stream](https://github.com/kofrasa/mingo-stream)

As of `v2.1.0` query evaluation is done lazily under the hood and can be streamed efficiently.
Inputs to `Query` and `Aggregator` can be iterator objects with signature `Object{next:Function}` to create a whole lazy chain from start to finish.

Transforming operators such as (`$sort`,`$group` etc) processes the whole backing sequence and return a new lazy object that yields the new results. This means at certain points in the pipeline the entire source may be realized iff the operator in use requires it. This is still done lazily and not at query construction time.

_This library is not necessary unless streaming the inputs from a file to `mingo`_

### CollectionMixin
A mixin object for `Backbone.Collection` which adds `query()` and `aggregate()` methods
- `query(criteria)` Performs a query on the collection and returns a `Mingo.Cursor` object.
- `aggregate(expressions)` Performs aggregation operation using the aggregation pipeline.

### find(collection, criteria [,projection])
Performs a query on a collection and returns a `Mingo.Cursor` object.

### remove(collection, criteria)
Returns the non-matched objects as a collection from executing a `Query` with the given criteria

### aggregate(collection, expressions)
Shorthand for `(new Aggregator(pipeline)).run(sequence)`

### addOperators(type, fn)
Register new operators for the given operator type