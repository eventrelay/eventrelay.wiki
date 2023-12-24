In EventRelay destinations define who and how events can be consumed by external clients. 

## Destination Types

1. GRPC API - pull based API to assist with applying back pressure in systems that consumer events from EventRelay
2. Webhook - push based event delivery 
3. Websocket
4. S3
5. Topic - this destinations type allows you to forward an event to another topic

## Query Filter

The query filter option on destinations allows you to selectively subscription to only events that that match the filter.

### Examples

You can query into the event data field:

`data.user.type == 'admin'` 

Matches event data `{"data": {"user": {"type": "admin"}}}`

You can query topic level event fields:

`name == 'user.created'` 

Matches event name `{"name": "user.created"}`

`source == 'server.a'` 

Matches event data `{"source": "server.a"}`



