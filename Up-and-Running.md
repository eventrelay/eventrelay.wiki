## Getting Started

If you have not already setup EventRelay locally use the [Getting Started](https://github.com/eventrelay/eventrelay/wiki/Getting-Started) guide to do that.

## Login

Once you have [setup](https://github.com/eventrelay/eventrelay/wiki/Local-Development) EventRelay locally you can visit [`http://localhost:9000/users/log_in`](http://localhost:9000/users/log_in) from your browser.

The initial seeded user in the database is:

email: `user@example.com`

password: `password123!@`

## Get an API token

Go to [API Keys](http://localhost:9000//api_keys) and click on the admin API Key. You will see a token value on the show view for that API Key. This token can be used to interact with all of the GRPC API.

The rest of this guide requires that you installed [`grpcurl`](https://github.com/eventrelay/eventrelay/wiki/Local-Development#optional-installs) as part of the optional installs in the local development setup guide.

## Make your first GRPC API query:

Lets retrieve a list of topics that have already been seeded to your database:

```
grpcurl -H "Authorization: Bearer {api_key_token}" -plaintext -proto event_relay.proto localhost:50051 eventrelay.Topics.ListTopics
```

On a freshly seeded database you should have at least a users topic:

```json
{
  "topics": [
    {
      "id": "...",
      "name": "users"
    }
  ]
}
```

Lets publish our first event to EventRelay:

```
grpcurl -H "Authorization: Bearer {api_key_token}" -plaintext -proto event_relay.proto -d '{"topic": "users", "durable": true, "events": [{"name": "user.created", "data": "{\"first_name\": \"Thomas\", \"last_name\": \"Brewer\", \"twitter_url\": \"https://twitter.com/th3mus1cman\"}", "source": "MyCoolApp", "context": {"ip_address": "127.0.0.1"}}]}' localhost:50051 eventrelay.Events.PublishEvents
```

🎉 You published your first event to EventRelay! Hopefully it is the beginning of a great lifelong friendship. 😃

Checkout the GRPC [guide](https://github.com/eventrelay/eventrelay/wiki/GRPC#examples-for-grpcurl) for more things you can do with the API.
