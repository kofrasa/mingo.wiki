Mingo allows extending the standard set of operators with user-defined ones.

The main operator categories are defined below.
- `aggregation` - operators used within the phases of the aggregation pipeline
- `group` - accumulator operators used only within the `$group` aggregation stage
- `pipeline` - aggregation pipeline stage operators
- `projection` - projection operators used only within the `$project` aggregation stage
- `query` - operators for matching documents during filtering


## Adding User-defined Operators
New operators can be added with the `Mingo.addOperators(type, f)` where
`type` is the category of operators to add and
`f` is a function which provides access to some `Mingo` internals necessary for writing new operators, and returns an object of new operators.

```js
Mingo.addOperator('query', function(m) {
  return {
    '$between': function (selector, value, args) {
      return value >= args[0] && value <= args[1];
    }
  };
});
```

The object `m` passed to the function exposes necessary internal operations for writing new operators. The functions on the object are:

- `key()` - returns the id key field
- `ops(type)` - return registered operators of the given type
- `resolve(obj, selector)` - resolve the value of the selector on the given object
- `computeValue(obj, expr, [selector])` - compute the value of the expression using the given object as context

### Query Operators
Query operator functions must have following the interface:

`fn(selector, value, args)` : `{Boolean|Mingo.Query}`

- `selector` - raw string name of the selector (typically field name or dot separated)
- `value` - resolved value of the selector for the current object
- `args` - the right hand side value of the selector

The example above can be rewritten as:
```js
Mingo.addOperator('query', function(m) {
  return {
    '$between': function (selector, value, args) {
      var query = {};
      query[expr] = {'$gte': args[0], '$lte': args[1]}
      return new Mingo.Query(query);
    }
  };
});
```

### Group Operators
Group operator functions must have the following interface:

`fn(collection, expr)` : `{*}`

- `collection` - an array of values from the selected field of the current object
- `expr` - unresolved right hand side expression of the operator


### Aggregate Operators
Aggregate operator functions must have the following interface:

`fn(obj, expr)`: `{*}`

- `obj` - current object from the collection
- `expr` - unresolved right hand side expression of the operator


### Pipeline Operators
Pipeline stage operator functions must have the following interface

`fn(collection, expr)`: `Array`

- `collection` - an array of values passed from the previous stage of the pipeline
- `expr` - unresolved right hand side expression of the operator


### Projection Operators
Projection operator functions must have the following interface

`fn(selector, value, expr)` : `{*}`

- `selector` - raw string name of the selector (typically field name or dot separated)
- `value` - resolved value of the selector for the current object
- `expr` - unresolved right hand side expression of the operator