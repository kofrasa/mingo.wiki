## Custom Operators
Mingo allows extending the standard set of operators with user-defined ones.

The main operator categories are defined below.
- `aggregation` - operators used within the phases of the aggregation pipeline
- `group` - accumulator operators used only within the `$group` aggregation stage
- `pipeline` - aggregation pipeline stage operators
- `projection` - projection operators used only within the `$project` aggregation stage
- `query` - operators for matching documents during filtering