### Mingo.Query(criteria, [projection])
Creates a `Mingo.Query` object with the given query criteria
- `test(obj)` Returns true if the object passes the query criteria, otherwise false.
- `find(collection, [projection])` Performs a query on a collection and returns a `Mingo.Cursor` object.
- `remove(collection)` Remove matching documents from the collection and return the remainder
- `stream()` Return a `Mingo.Stream` to filter and transform JSON objects from a readable stream. Use via [mingo-stream](https://www.npmjs.com/package/mingo-stream)

### Mingo.Aggregator(expressions)
Creates a `Mingo.Aggregator` object with a collection of aggregation pipeline expressions
- `run()` Apply the pipeline operations over the collection by order of the sequence added

### Mingo.Cursor(collection, query, [projection])
Creates a `Mingo.Cursor` object which holds the result of applying the query over the collection
- `all()` Returns all the matched documents in a cursor as a collection.
- `first()` Returns the first documents in a cursor.
- `last()` Returns the last document in a cursor
- `count()` Returns a count of the documents in a cursor.
- `limit(n)` Constrains the size of a cursor's result set.
- `skip(n)` Returns a cursor that begins returning results only after passing or skipping a number of documents.
- `sort(modifier)` Returns results ordered according to a sort specification.
- `next()` Returns the next document in a cursor.
- `hasNext()` Returns true if the cursor has documents and can be iterated.
- <strike>`max(expression)` Specifies an exclusive upper index bound for a cursor.</strike>
- <strike>`min(expression)` Specifies an inclusive lower index bound for a cursor.</strike>
- `map(callback)` Applies a function to each document in a cursor and collects the return values in an array.
- `forEach(callback)` Applies a JavaScript function for every document in a cursor.

### Mingo.Stream(query, [options]) - _NodeJS only_
A Transform stream that can be piped from/to any readable/writable JSON stream.

### Mingo.CollectionMixin
A mixin object for `Backbone.Collection` which adds `query()` and `aggregate()` methods
- `query(criteria)` Performs a query on the collection and returns a `Mingo.Cursor` object.
- `aggregate(expressions)` Performs aggregation operation using the aggregation pipeline.

### Mingo.find(collection, criteria, [projection])
Performs a query on a collection and returns a `Mingo.Cursor` object.

### Mingo.remove(collection, criteria)
Returns the non-matched objects as a collection from executing a `Mingo.Query` with the given criteria

### Mingo.aggregate(collection, expressions)
Performs aggregation operation using the aggregation pipeline.

### Mingo.addOperators(type, fn)
Register new operators for the given operator category type