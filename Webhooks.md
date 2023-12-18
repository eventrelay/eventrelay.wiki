## Inbound Webhooks

More to come soon. 


## Outbound Webhooks

### Signature Validation

Each webhook request that EventRelay sends includes a `X-Event-Relay-Signature` header that includes a signature. That signature is calculated by hashing the body of the request with a signing secret associated with the [Subscription](https://github.com/eventrelay/eventrelay/wiki/Subscriptions) that the webhook is for.

This is how it is created in Elixir:

```Elixir
:crypto.mac(:hmac, :sha256, subscription_signing_secret, webhook_request_body)
|> Base.encode16()
|> String.downcase()
```