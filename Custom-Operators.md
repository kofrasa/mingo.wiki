Mingo supports adding custom operators.

The main operator categories are defined below.
- <strike>`OP_AGGREGATE` - expression operators used in the aggregation pipeline stage.</strike> `1.x.x`
- `OP_EXPRESSION` - expression operators used in the aggregation pipeline stage. >= `2.0.0`
- `OP_GROUP` - accumulator operators used within the `$group` aggregation stage
- `OP_PIPELINE` - aggregation pipeline stage operators
- `OP_PROJECTION` - projection operators used in the `$project` aggregation stage
- `OP_QUERY` - operators for matching documents during filtering


## Adding Custom Operators
Custom operators can be added with the `Mingo.addOperators(type, f)` where
`type` is the category of operators to add and
`f` is a function which returns an object of new operators.

```js
Mingo.addOperators(mingo.OP_QUERY, function(_) {
  return {
    '$between': function (selector, value, args) {
      return value >= args[0] && value <= args[1];
    }
    // other operators here
  };
});
```

The object *`_`* passed to the function provides access to `mingo` internals useful for writing operators. These are explained below.

functions
--------
- `idKey()` - returns the id key field (>= `v1.3.0`)
- `ops(type)` - return registered operators of the given operator class `OP_XXX`
- `resolve(obj, selector)` - resolve the value of the selector on the given object
- `computeValue(obj, expr, [selector])` - compute the value of the expression for a given object

### Query Operators
Query operator functions must have following the interface:

`fn(selector, value, args)`: `{Boolean}`

- `selector` - raw string name of the selector (typically field name or dot separated)
- `value` - resolved value of the selector for the current object
- `args` - the right hand side value of the selector

### Group Operators
Group operator functions must have the following interface:

`fn(collection, expr)`: `{*}`

- `collection` - an array of values from the selected field of the current object
- `expr` - unresolved right hand side expression of the operator

```js
mingo.addOperators(mingo.OP_GROUP, function (_) {
  return {
    '$stddev': function (collection, expr) {
      var result = mingo.aggregate(collection, [{$group: {avg: {$avg: expr}}}]);
      var avg = result[0].avg;
      var diffs = _.map(collection, function (item) {
        var v = _.computeValue(item, expr) - avg;
        return v * v
      });
      var variance = _.reduce(diffs, function (memo, val) {
          return memo + val
        }, 0) / diffs.length;
      return Math.sqrt(variance);
    }
  };
});
```

### Aggregate Operators
Aggregate operator functions must have the following interface:

`fn(obj, expr)`: `{*}`

- `obj` - current object from the collection
- `expr` - unresolved expression value of the operator


### Pipeline Operators
Pipeline stage operator functions must have the following interface

`fn(collection, expr)`: `Array`

- `collection` - an array of values passed from the previous stage of the pipeline
- `expr` - unresolved expression value of the operator

```js
mingo.addOperators(mingo.OP_PIPELINE, function (_) {
  return {
    '$pluck': function (collection, expr) {
      return collection.map(function (item) {
        return _.resolve(item, expr);
      });
    }
  };
});
```

### Projection Operators
Projection operator functions must have the following interface

`fn(selector, value, expr)`: `{*}`

- `selector` - raw string name of the selector (field name or dot separated field path)
- `value` - resolved current object value for the given selector (`lhs`)
- `expr` - unresolved right hand side expression of the selector (`rhs`)