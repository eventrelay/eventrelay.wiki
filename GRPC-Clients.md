## Ruby GRPC Client

### Prerequisite

Install: 

`gem install grpc`

`gem install grpc-tools`

Generate the client by running in the root directory:

`grpc_tools_ruby_protoc --ruby_out=clients/ruby --grpc_out=clients/ruby ./event_relay.proto`
