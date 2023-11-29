## Login


## Get an API token


## Make your first GRPC API query:

`grpcurl -H "Authorization: Bearer {api_key_token}" -plaintext -proto event_relay.proto -d '{"name": "metrics"}' localhost:50051 eventrelay.Topics.CreateTopic`