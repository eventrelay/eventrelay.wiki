There are tree types of API keys: admin, producer and consumer.

An admin api key can perform any action via the GRPC API.

A producer api key is allowed to publish events for the topics that are associated with the api key.

A consumer api key is allowed to consume/pull events for subscriptions that are associated with the api key.


## GRPC TLS Authentication

The GRPC API uses both TLS authentication and API Key/Token based authentication. The TLS authentication requires a certificate and key for each client, a certificate and key for the server and a certificate authority. 

TLS authentication can be disabled by setting `export ER_USE_GRPC_TLS=FALSE` in your shell or in the [docker-compose.yml](https://github.com/eventrelay/eventrelay/blob/main/docker-compose.yml#L49) when running in development.

### Configuration

To configure the TLS authentication for the GRPC API you will need to set 4 ENV vars. Below contains instructions on how to generate the certificates and private keys. If you are running EventRelay locally with the docker compose setup you will not need to generate any certificates or keys since they are already set for you in the [docker-compose.yml](https://github.com/eventrelay/eventrelay/blob/main/docker-compose.yml). Please do not use the certificates and keys in the docker-compose.yml in production. 

- `ER_CA_CRT` - certificate authority certificate
- `ER_CA_KEY` - certificate authority private key
- `ER_GRPC_SERVER_CRT` - server certificate
- `ER_GRPC_SERVER_KEY` - server private key 

### Generate a Certificate Authority

There is a mix task that you can use the generate a certificate authority. 

`mix ca.gen --name "EventRelay"`

The above task will generate two files. `eventrelay.pem` which is the CA certificate and `eventrelay_key.pem` which is the CA private key.

### Generate a Server Certificate and Key

There is a mix task that you can use the generate a TLS certificate and private key. 

`mix ca.gen.tls --name "EventRelayServer" --alt-names "localhost"`

The above task will generate two files. `eventrelayserver.pem` which is the TLS certificate and `eventrelayserver_key.pem` which is the TLS private key.

### Generate a Client Certificate and Key

This does not need to be done because when you create an API Key EventRelay will generate a client certificate and private key for you.

`mix ca.gen.tls --name "EventRelayClient" --alt-names "localhost"`

The above task will generate two files. `eventrelayclient.pem` which is the TLS certificate and `eventrelayclient_key.pem` which is the TLS private key.

