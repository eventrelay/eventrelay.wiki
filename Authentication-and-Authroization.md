There are tree types of API keys: admin, producer and consumer.

An admin api key can perform any action via the GRPC API.

A producer api key is allowed to publish events for the topics that are associated with the api key.

A consumer api key is allowed to consume/pull events for subscriptions that are associated with the api key.