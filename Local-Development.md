## Bare Metal

### Prerequisite Installs

#### Postgres

[Install on Mac](https://www.postgresql.org/download/macosx/) | [Install on Windows](https://www.postgresql.org/download/windows/) | [Install Linux](https://www.postgresql.org/download/linux/ubuntu/)

EventRelay expects a `postgres` user with the password of `postgres` running on `localhost`. This user should have the privileges to create databases. The instructions below will end up with you creating a development database names `event_relay_dev`.

#### Redis

[Install on Mac](https://redis.io/docs/install/install-redis/install-redis-on-mac-os/) | [Install on Windows](https://redis.io/docs/install/install-redis/install-redis-on-windows/) | [Install on Linux](https://redis.io/docs/install/install-redis/install-redis-on-linux/)

#### Languages

You can install the programming languages any way you prefer but we recommend [asdf](https://asdf-vm.com/guide/getting-started.html). 

The simplest way to install `asdf` is to use the git method: 

```
git clone https://github.com/asdf-vm/asdf.git ~/.asdf --branch v0.13.1
```

[Elixir](https://github.com/asdf-vm/asdf-elixir)

Add the Elixir plugin

`asdf plugin add elixir`

Install Elixir

`asdf install elixir 1.15.4-otp-26`

[Erlang](https://github.com/asdf-vm/asdf-erlang)

Add the Erlang plugin

`asdf plugin add erlang`

Install Erlang

`asdf install erlang 26.0.2`

[Node](https://github.com/asdf-vm/asdf-nodejs)

Add the Node plugin

`asdf plugin add nodejs`

Install Node

`asdf install nodejs 18.17.1`

### Optional installs

[grpcurl](https://github.com/fullstorydev/grpcurl) - A curl-like cli tool to make GRPC requests to a GRPC API ([🚀 examples](https://github.com/eventrelay/eventrelay/wiki/GRPC#get-a-list-of-topics))

[ghz](https://ghz.sh/docs/install) - load testing cli tool for GRPC APIs

Clone the repo `git clone git@github.com:eventrelay/eventrelay.git` and `cd eventrelay` into the root of the repo.

You will need to set the following ENV vars in your shell:

```
export ER_DATABASE_URL="postgres://postgres@localhost:5432/event_relay_dev"
export ER_REDIS_URL="redis://localhost:6379"
```

To start the server:

- Install dependencies with `mix deps.get`
- Create and migrate your database with `mix ecto.setup`
- Start Phoenix endpoint with `mix phx.server` or inside IEx with `iex -S mix phx.server`

Checkout the [Up and Running](https://github.com/eventrelay/eventrelay/wiki/Up-and-Running) guide to start using EventRelay.

## Docker Compose

coming soon...