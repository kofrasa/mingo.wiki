Mingo supports adding custom operators.

The main operator categories are defined below.
- ~`OP_AGGREGATE` - expression operators used in the aggregation pipeline stage.~ 
- `OP_EXPRESSION` - expression operators used in the aggregation pipeline stage. Since `2.0.0`
- ~`OP_GROUP` - accumulator operators used with `$group` and other aggregation pipeline stages.~
- `OP_ACCUMULATOR` - accumulator operators used with `$group` and other aggregation pipeline stages. Since `3.0.0`
- `OP_PIPELINE` - aggregation pipeline stage operators
- `OP_PROJECTION` - projection operators used in the `$project` aggregation stage
- `OP_QUERY` - operators for matching documents during filtering


## Adding Custom Operators
Custom operators can be added with the `addOperators(type, f)` where
`type` is the category of operators to add and
`f` is a function which returns an object of new operators.

```js
import { addOperators, OP_QUERY } from 'mingo'

addOperators(QUERY, function(_) {
  return {
    '$between': function (selector, value, args) {
      return value >= args[0] && value <= args[1];
    }
    // other operators here
  };
});
```

The object passed to the function provides access to internal functions useful for writing operators. This is a convenience to avoid having to explicitly import them. These are explained below.

### Functions

- `idKey()` - returns the id key field (>= `v1.3.0`)
- ~`ops(type)`~ - return registered operators of the given operator class `OP_XXX`
- `getOperator(cls: OperatorClass, operatorName: string): Callback<any>` - return the defined operator function for `name` from the given operator class.
- `resolve(obj: object, selector: string): any` - resolve the value of the selector on the given object
- `resolveGraph(obj: object, selector: string): object` - resolve the object graph of the selector on the given object
- `computeValue(obj: object, expr, [operator|field]): any` - compute the value of the expression for a given object

### Types

- `OperatorClass` : `OP_ACCUMULATOR | OP_EXPRESSION | OP_PIPELINE | OP_PROJECTION | OP_QUERY`

### Query Operators

Query operator functions must have following the interface:

`function(selector: string, lhs: any, rhs: any): boolean`

- `selector` - raw string name of the selector (typically field name or dot separated)
- `lhs` - resolved value of the selector for the current object
- `rhs` - the right hand side value of the selector

### Accumulator Operators
Accumulator operator functions must have the following interface:

`function(collection: any[], expr: any): any`

- `collection` - an array of values from the selected field of the current object
- `expr` - unresolved right hand side expression of the operator

```js
import { aggregate, addOperators, useOperators, OP_ACCUMULATOR, enableSystemOperators } from 'mingo'
import { $group } from 'mingo/operators/pipeline'
import { $avg } from 'mingo/operators/accumulators'

// ensure that the operators used are registered. 
useOperators(OP_ACCUMULATOR, { $avg })
useOperators(OP_PIPELINE, { $group })

// alternative enable all system operators with 'enableSystemOperators()'
// Note that this makes bundle sizes bigger because it includes all defined operators

addOperators(OP_ACCUMULATOR, function (_) {
  return {
    '$stddev': function (collection, expr) {
      var result = aggregate(collection, [{$group: {avg: {$avg: expr}}}]);
      var avg = result[0].avg;
      var diffs = collection.map(function (item) {
        var v = _.computeValue(item, expr) - avg;
        return v * v
      });
      var variance = diffs.reduce((memo, val) => memo + val, 0) / diffs.length
      return Math.sqrt(variance);
    }
  };
});
```

### Aggregate Operators
Aggregate operator functions must have the following interface:

`function(obj: object, expr: any): any`

- `obj` - current object from the collection
- `expr` - unresolved expression value of the operator


### Pipeline Operators
Pipeline stage operator functions must have the following interface

`function(collection: Iterator, expr: any): Iterator`

- `collection` - an iterator of objects provided to initial stage or from preceding stage of the pipeline
- `expr` - unresolved expression value of the operator

```js
import { addOperators, OP_PIPELINE } from 'mingo'

addOperators(OP_PIPELINE, function (_) {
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

`function(selector: string, value: any, expr: any): any`

- `selector` - raw string name of the selector (field name or dot separated field path)
- `value` - resolved current object value for the given selector (`lhs`)
- `expr` - unresolved right hand side expression of the selector (`rhs`)