## Docker Compose

### Prerequisite Installs

#### Docker

You will need [docker](https://docs.docker.com/engine/install/) installed.

#### Docker Compose

You will also need [docker compose](https://docs.docker.com/compose/install/) installed.

If you'd like to use Redis as the [Hammer](https://github.com/ExHammer/hammer-backend-redis/tree/master) rate limiter backend, be sure to uncomment the Redis and Hammer related variables in the Docker Compose file.

### Optional installs (but highly recommended)

[just](https://github.com/casey/just#installation) - like make but in Rust

If it is you first time running EventRelay you will need to create and migrate your database with `just run mix ecto.setup`

Then you can start the servers with `just up`

All mix commands can be run by prefixing them with `just run`.

Examples:

- `just run mix test` 
- `just run mix compile` 
- `just run mix format`
- `just run mix ecto.gen.migration`

Other useful `just` commands:

- `just up` - start the servers
- `just down` - stop the servers
- `just restart` - stop and start the servers
- `just logs` or `just l` - to tail the logs
- `just test` or `just t` - to run the tests
- `just format` or `just f` - to run the formatter

You can get a list of all the `just` commands by simply running `just` in your terminal.

Feel free to [submit a PR](https://github.com/eventrelay/eventrelay/pulls) if there are any common development commands that are not already in the `jultfile`.

If you did not install `just` then you will need to run all your commands the standard docker compose way.

- `docker compose up -d` - to run the servers
- `docker compose down` - to stop the servers
- `docker compose logs -f` - to tail the logs
- `docker compose --rm event_relay mix test` - to run the tests
- and so on...

Checkout the [Up and Running](https://github.com/eventrelay/eventrelay/wiki/Up-and-Running) guide to start using EventRelay.


## Bare Metal

### Prerequisite Installs

#### Postgres

[Install on Mac](https://www.postgresql.org/download/macosx/) | [Install on Windows](https://www.postgresql.org/download/windows/) | [Install Linux](https://www.postgresql.org/download/linux/ubuntu/)

EventRelay expects a `postgres` user with the password of `postgres` running on `localhost`. This user should have the privileges to create databases. The instructions below will end up with you creating a development database names `event_relay_dev`.

#### Redis (Optional)

[Install on Mac](https://redis.io/docs/install/install-redis/install-redis-on-mac-os/) | [Install on Windows](https://redis.io/docs/install/install-redis/install-redis-on-windows/) | [Install on Linux](https://redis.io/docs/install/install-redis/install-redis-on-linux/)

If you'd like to use Redis as the [Hammer](https://github.com/ExHammer/hammer-backend-redis/tree/master) rate limiter backend, be sure to set this ENV variable: `export ER_HAMMER_BACKEND="redis"`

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

### Installing EventRelay and Configuration

Clone the repo `git clone git@github.com:eventrelay/eventrelay.git` and `cd eventrelay` into the root of the repo.

You will need to [generate](https://github.com/eventrelay/eventrelay/wiki/Authentication-and-Authorization#configuration) some TLS certificates and keys for authentication.

You will need to set the following ENV vars in your shell:

```
export ER_DATABASE_URL="postgres://postgres@localhost:5432/event_relay_dev"
export ER_TEST_DATABASE_URL="postgres://postgres@localhost:5432/event_relay_test"
export ER_REDIS_URL="redis://localhost:6379"
```

To run the tests:

`mix test`

To start the server:

- Install dependencies with `mix deps.get`
- Create and migrate your database with `mix ecto.setup`
- Start Phoenix endpoint with `mix phx.server` or inside IEx with `iex -S mix phx.server`

Checkout the [Up and Running](https://github.com/eventrelay/eventrelay/wiki/Up-and-Running) guide to start using EventRelay.



