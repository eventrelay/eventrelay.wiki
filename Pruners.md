EventRelay supports to basic types of pruners - time and count based. A pruner deletes events in a given topic based on the configuration you specify. Pruners can also be given a query filter that will allow you selectively delete events. An example might be you want to only delete events for a certain set of group_keys at a different interval. ex. `group_key in ['basic_customer_1', 'basic_cutomer_2']` or `data.customer.type == 'basic_plan'`

For a count based pruner you need to set the type to `count` and a config with a `max_count` value:

```
{"max_count" => 100}
```

For a time based pruner you need to set a type to `time` and a config with a `max_age` value:

```
{"max_age" => 900}
```

The `max_age` is a value in seconds. The pruner will prune an events in a topic that are older than from the current time - the max_age.
