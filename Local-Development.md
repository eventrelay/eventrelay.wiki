## Bare Metal

### Prerequisite Installs

#### Postgres

[Install on Mac](https://www.postgresql.org/download/macosx/) | [Install on Windows](https://www.postgresql.org/download/windows/) | [Install Linux](https://www.postgresql.org/download/linux/ubuntu/)

EventRelay expects a `postgres` user with the password of `postgres` running on `localhost`. This user should have the privileges to create databases. The instructions below will end up with you creating a development database names `event_relay_dev`.

#### Redis

[Install on Mac](https://redis.io/docs/install/install-redis/install-redis-on-mac-os/) | [Install on Windows](https://redis.io/docs/install/install-redis/install-redis-on-windows/) | [Install on Linux](https://redis.io/docs/install/install-redis/install-redis-on-linux/)

### Optional installs

[grpcurl](https://github.com/fullstorydev/grpcurl) - A curl-like cli tool to make GRPC requests to a GRPC API ([🚀 examples](https://github.com/eventrelay/eventrelay/wiki/GRPC#get-a-list-of-topics))

To start the server:

- Install dependencies with `mix deps.get`
- Create and migrate your database with `mix ecto.setup`
- Start Phoenix endpoint with `mix phx.server` or inside IEx with `iex -S mix phx.server`

Now you can visit [`localhost:9000`](http://localhost:9000) from your browser.

## Docker Compose

coming soon...