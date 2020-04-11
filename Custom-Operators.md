## Adding Custom Operators
Custom operators can be added with the `addOperators(type, f)` where
`type` is the kind of operators to add and `f` is a function which returns an object of new operators.

The function `f` accepts an object which includes helper functions most useful for writing new operators. This is a convenience to avoid having to explicitly import them. These are explained below.

### Helpers

The helpers include these methods

- `resolve(obj: object, selector: string): any` - resolve the value of the selector on the given object
- `computeValue(obj: object, expr: any, operator: string, options: Options): any` - compute the value of the operator expression for a given object

### OperatorType

This defines the different kind of operator groups

- `ACCUMULATOR`
- `EXPRESSION`
- `PIPELINE`
- `PROJECTION`
- `QUERY`

### Query Operators

`function(selector: string, lhs: any, rhs: any, options: Options): boolean`

- `selector` - raw string name of the selector (typically field name or dot separated)
- `lhs` - resolved value of the selector for the current object
- `rhs` - the right hand side value of the selector
- `options` - options to function from root object

Example:

```js
import { addOperators, OperatorType } from 'mingo/core'

addOperators(OperatorType.QUERY, function(_) {
  return {
    '$between': function (selector, value, args) {
      return value >= args[0] && value <= args[1];
    }
    // other operators here
  };
});
```

### Accumulator Operators

`function(collection: any[], expr: any, options: Options): any`

- `collection` - an array of values from the selected field of the current object
- `expr` - unresolved right hand side expression of the operator
- `options` - options to function from root object

Example:

```js
import { addOperators, useOperators, OperatorType } from 'mingo/core'
import { $group } from 'mingo/operators/pipeline'
import { $avg } from 'mingo/operators/accumulators'

// ensure that the operators used are registered. 
useOperators(OperatorType.ACCUMULATOR, { $avg })
useOperators(OperatorType.PIPELINE, { $group })

// alternative enable all system operators with 'enableSystemOperators()'
// Note that this makes bundle sizes bigger because it includes all defined operators

addOperators(OperatorType.ACCUMULATOR, function (m) {
  return {
    '$stddev': function (collection, expr, options) {
      var result = aggregate(collection, [{$group: {avg: {$avg: expr}}}]);
      var avg = result[0].avg;
      var diffs = collection.map(function (item) {
        var v = m.computeValue(item, expr, null, options) - avg;
        return v * v
      });
      var variance = diffs.reduce((memo, val) => memo + val, 0) / diffs.length
      return Math.sqrt(variance);
    }
  };
});
```

### Aggregate Operators

`function(obj: object, expr: any, options: Options): any`

- `obj` - current object from the collection
- `expr` - unresolved expression value of the operator
- `options` - options to function from root object

### Pipeline Operators

`function(collection: Iterator, expr: any, options: Options): Iterator`

- `collection` - an iterator of objects provided to initial stage or from preceding stage of the pipeline
- `expr` - unresolved expression value of the operator
- `options` - options to function from root object

Example:

```js
import { addOperators, OperatorType } from 'mingo/core'

addOperators(OperatorType.PIPELINE, function (m) {
  return {
    '$pluck': function (collection, expr) {
      return collection.map(function (item) {
        return m.resolve(item, expr);
      });
    }
  };
});
```

### Projection Operators

`function(selector: string, value: any, expr: any, options: Options): any`

- `selector` - raw string name of the selector (field name or dot separated field path)
- `value` - resolved current object value for the given selector (`lhs`)
- `expr` - unresolved right hand side expression of the selector (`rhs`)
- `options` - options to function from root object.