## Adding Custom Operators
Custom operators can be added with the [useOperators(type, operatorMap)](http://kofrasa.net/mingo/modules/core.html#useOperators) where
`type` is the kind of operators to add and `operatorMap` is record of string name  key (with `$` prefix) mapped to the function implementation of the specific operator type.

Once an operator name has been registered the function referenced cannot be replaced. This ensures that behaviour of operators remain consistent at runtime.

### Operators

Each operator type function has a different signature and must be registered with the correct type.

- [AccumulatorOperator](http://kofrasa.net/mingo/modules/core.html#AccumulatorOperator)
- [ExpressionOperator](http://kofrasa.net/mingo/modules/core.html#ExpressionOperator)
- [ProjectionOperator](http://kofrasa.net/mingo/modules/core.html#ProjectionOperator)
- [PipelineOperator](http://kofrasa.net/mingo/modules/core.html#PipelineOperator)
- [WindowOperator](http://kofrasa.net/mingo/modules/core.html#WindowOperator)
- [QueryOperator](http://kofrasa.net/mingo/modules/core.html#QueryOperator)