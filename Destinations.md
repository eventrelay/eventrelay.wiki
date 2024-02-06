In EventRelay destinations define who and how events can be consumed by external clients. 

## Destination Types

1. GRPC API - pull based API to assist with applying back pressure in systems that consumer events from EventRelay
2. Webhook - push based event delivery 
3. Websocket
4. File - push events to a file based destinations (S3, etc) in different formats (jsonl, parquet)
5. Topic - this destinations type allows you to forward an event to another topic
6. Database - insert events in an external database (Postgres, BigQuery)

## Query Filter

The query filter option on destinations allows you to selectively subscription to only events that that match the filter.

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

