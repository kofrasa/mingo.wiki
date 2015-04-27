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

### Query Operators
Query operator functions must have the interface:

`fn(selector, value, args): {Boolean|Mingo.Query}`

- `selector` raw string name of the selector (typically field name or dot separated)
- `value` resolved value of the field selector on the current object
- `args` the right hand side value of the selector

The example above can be rewritten as:
```js
Mingo.addOperator('$between', function (expr, value, args) {
  var query = {};
  query[expr] = {'$gte': args[0], '$lte': args[1]}
  return new Mingo.Query(query);
});
```

### Group Operators
Group operators have the interface:
