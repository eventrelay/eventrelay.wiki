## Filters

Filters events using a familiar SQL-like syntax.

### Examples

Query topic level event fields:

```
name == 'user.created'
```

Matches event name `{"name": "user.created"}`

```
source == 'server.a'`
```

Matches event data `{"source": "server.a"}`

Query into the event data field:

```
data.user.type == 'admin'
```

Matches event data `{"data": {"user": {"type": "admin"}}}`

Complex Queries

```
name == 'user.updated' AND (data.user.organization_id == "123" OR (data.user.department_id in ["345", "678"] AND data.user.last_signin > '2023-07-10T15:00:00.000Z'::DATETIME'))
```

### Support Comparison Operators

`==`, `!=`, `<`, `<=`, `>`, `>=`, `in`

### Support Logical Operators

`AND` and `OR`

Learn more: [predicated](https://github.com/themusicman/predicated])