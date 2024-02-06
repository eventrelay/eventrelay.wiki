A good place to start is our [Getting Started](https://github.com/eventrelay/eventrelay/wiki/Getting-Started) guide.


## Core Concepts

### Events

Events are stored in a per topic table in the Postgres database. EventRelay at its core is about moving events from one place to another. Whether that is from the API to storage in the database in the case of durable events, from the API to a websocket consumer for durable and non-durable events, or from a source via an ingestor to a consumer via the API. Events are the foundational concept in EventRealy.

Read more about [events](https://github.com/eventrelay/eventrelay/wiki/Events)

### Topics

A topic is like a bucket that is used to organize your events. It is composed of 2 parts:

Ex. `users:123`

The first part `users` is the topic name (character limit of 50) and the second part `123` is the topic id - which is optional. The topic id if provided allows you to scope access to the topic. 

More examples of valid topics:

Ex.

- `form_submissions`
- `signups:987`

A topic name can only be a max of 50 characters.

Read more about [topics](https://github.com/eventrelay/eventrelay/wiki/Topics)

### Sources

Read more about [sources](https://github.com/eventrelay/eventrelay/wiki/Sources)

### Destinations

In EventRelay destinations define who and how events can be consumed by external clients. There are a few different types of destinations: API, webhook, websocket, and S3.

Read more about [destinations](https://github.com/eventrelay/eventrelay/wiki/Destinations)

### Metrics

Metrics are ways of deriving aggregate data about the events that are stored in EventRelay.

Read more about [metrics](https://github.com/eventrelay/eventrelay/wiki/Metrics)

### Pruners

Pruners delete events in a given topic based on the configuration you specify.

Read more about [pruners](https://github.com/eventrelay/eventrelay/wiki/Pruners)


### API Keys

API Keys control access to the various APIs that clients can use to interact with EventRelay.

**APIs**

- GRPC API (main)
- REST API 
    - only supports publishing events
- Websockets 
    - only supports publishing events and consuming events 
    - uses JWT based authentication and authorization
    - an API key can be used to [generate a JWT token](https://github.com/eventrelay/eventrelay/wiki/GRPC#create-jwt-token)
    
Read more about [authentication and authorization](https://github.com/eventrelay/eventrelay/wiki/Authentication-and-Authroization)

## Delivery Guarantees

For websocket and streaming GRPC API there is a best effort attempt to deliver the event. What this means is EventRelay will
attempt to deliver the event but if there are network issue or a client is not connected at the time the event occurs the event wil notbe received by the client. There is no acknowledgement mechanism or offset tracking via these 2 channels.

For webhooks any 2xx HTTP response status will be accepted as acknowledgement of receiving the event. Any other HTTP
status will be considered a failure to acknowledge receiving the event and the event will be retried according
to the webhook retry configuration. By default up to 20 attempts will be made before it is marked as undeliverable.
~~Webhooks are also processed in order per topic per destination so if EventRelay gets something other than a 2xx response
it will pause sending events for that topic/destination to preserve the order.~~

## GRPC API

See the [wiki](https://github.com/eventrelay/eventrelay/wiki/GRPC) for more about the GRPC API.