# Freyr Message Broker

Standalone PHP messaging library: transactional outbox on a partitioned PostgreSQL table, consumer-side deduplication and dead-lettering with replay, and an AMQP producer and consumer. Messages are JSON. Plain PDO storage on PostgreSQL, no framework coupling.

## What it is

True **exactly-once** processing is rare and genuinely hard to build in PHP — it normally means hand-rolling a transactional outbox, consumer-side deduplication, and dead-lettering for every project. Freyr Message Broker packages that machinery as a reusable library: produce inside your database transaction, and the message reaches its transport with **at-least-once delivery + consumer-side deduplication** — exactly-once *processing* — with poison messages dead-lettered and replayable.

It runs over **AMQP (RabbitMQ)** so you adopt it within your existing infrastructure instead of standing up a new broker: competing-consumer queues, routed by message name. It gives no ordering guarantee: rows publish in any order, and consumers must be order-insensitive.

> **Status: 0.x.** No stable release yet; every API may change between minor versions.
> A minor release (0.**x**.0) holds a major change and can break code. A patch release
> (0.x.**y**) holds smaller improvements and fixes.

## Packages

The library has five Composer packages, each with its own version and its own
tag. This repo is the core package (at the root) and the development repo of
all five. Each adapter package is one folder of this repo; a read-only repo
with the name of the package holds a copy of the folder, and Packagist reads
the package from it. Issues and pull requests for all five packages go to
[freyr/message-broker](https://github.com/freyr/message-broker).

| Package | Folder in this repo | Namespace | What it holds |
|---|---|---|---|
| [`freyr/message-broker`](README.md) (the core) | `/` (`src/`, `tests/`, `docs/`) | `Freyr\MessageBroker\` | The ports, the relay loop, the delivery processor, retry and dead letters, the wire format, the console commands, the webhook delivery queue and the test kit. |
| [`freyr/message-broker-storage-postgresql`](packages/storage-postgresql/README.md) | `packages/storage-postgresql/` | `Freyr\MessageBroker\Storage\PostgreSql\` | The outbox, deduplication, dead-letter and webhook delivery stores, the transaction, the schema installers, the retention, and the rate limiter and circuit breaker of the webhook lanes. |
| [`freyr/message-broker-transport-amqp`](packages/transport-amqp/README.md) | `packages/transport-amqp/` | `Freyr\MessageBroker\Transport\Amqp\` | The AMQP publisher and consumer, the wait-queue retry, the dead letter sink and the config classes. |
| [`freyr/message-broker-webhook-http`](packages/webhook-http/README.md) | `packages/webhook-http/` | `Freyr\MessageBroker\Webhook\Http\` | The webhook sender: signed parallel `POST` requests (Standard Webhooks) with Symfony HttpClient, the response classifier and the private network check. |
| [`freyr/message-broker-ratelimit-redis`](packages/ratelimit-redis/README.md) | `packages/ratelimit-redis/` | `Freyr\MessageBroker\RateLimit\Redis\` | The rate limit store of the webhook lanes: atomic Lua scripts with a phpredis, Relay or Predis client. |

Each adapter requires one minor line of the core (`^0.15`). A minor release of
the core is breaking, so each adapter gets a new constraint and a release
after it. The upgrade from the one package of 0.14.x is in
[UPGRADE.md](UPGRADE.md).

## Install

Install the core and the adapters that you use:

```bash
composer require freyr/message-broker \
    freyr/message-broker-storage-postgresql \
    freyr/message-broker-transport-amqp
```

For webhooks, add `freyr/message-broker-webhook-http` and, for a Redis rate
limit store, `freyr/message-broker-ratelimit-redis`.

Requires PHP 8.4 or 8.5 (tested in CI on both). The PostgreSQL package needs
`ext-pdo_pgsql` and PostgreSQL 14+. The Redis package needs `ext-redis` or
`predis/predis`, and Redis 7.0+ or Valkey 7.2+. `ext-pcntl` gives the relay and
the consumer a graceful shutdown on SIGTERM.

## Quickstart

Define a message, produce it inside your own database transaction, run the
schema setup, relay it over AMQP, and consume it with deduplication
and retry — five steps, one lane, end to end. See
[docs/QUICKSTART.md](docs/QUICKSTART.md) for a runnable produce → relay →
consume example.

## The lane concept

One outbox table holds every produced message; each row is tagged with a
lane, a named drain of that table. Lanes isolate workloads from each other.
Any number of identical relay workers drain one lane in parallel; scale by
adding workers to the lane. By default the relay marks rows published and never deletes
them. The command `message-broker:outbox:maintain` drops daily partitions
after the retention period (default 7 days). A partition with unpublished rows is kept, and the command exits non-zero, unless `--drop-unpublished` is set — see [docs/RELAY.md](docs/RELAY.md) and
[packages/storage-postgresql/docs/RETENTION.md](packages/storage-postgresql/docs/RETENTION.md).

## Published rows: mark or delete

The PostgreSQL outbox store has one setting for published rows,
`PublishedRows`:

```php
use Freyr\MessageBroker\Storage\PostgreSql\PostgreSqlOutboxStore;
use Freyr\MessageBroker\Storage\PostgreSql\PublishedRows;

new PostgreSqlOutboxStore($pdo);                          // PublishedRows::Mark, the default
new PostgreSqlOutboxStore($pdo, PublishedRows::Delete);   // delete each row after its publish
new PostgreSqlOutboxStore($pdo, PublishedRows::from('delete')); // from configuration
```

- `Mark` sets `published_at`, and the rows stay until their partition expires: a
  record of each published message, and a stable claim plan under a steady load.
- `Delete` removes each row in the claim transaction, after the broker confirm.
  It used less PostgreSQL CPU and half the WAL when the relay drained a backlog,
  and more CPU under a steady load (median of 4 runs).

Set it on the store of the relay; the producer can keep the default. The
measurements and the choice are in
[packages/storage-postgresql/docs/STORAGE.md](packages/storage-postgresql/docs/STORAGE.md#published-rows-mark-or-delete).

## Documentation

- [Quickstart](docs/QUICKSTART.md) — produce → relay → consume, end to end, and webhooks (uses the core and the four adapters)

Core (`docs/`):

- [Relay and lanes](docs/RELAY.md) — lanes, the relay loop, failure handling, backoff
- [Delivery processor and retry](docs/CONSUMER.md) — the exactly-once algorithm, the retry policy
- [Ports](docs/PORTS.md) — the ports and the classes that implement them
- [CLI Reference](docs/CLI_REFERENCE.md) — every shipped console command
- [DLQ Operations](docs/DLQ_OPERATIONS.md) — inspecting, replaying, and purging dead letters
- [Production](docs/PRODUCTION.md) — deployment, graceful shutdown, observability, scaling
- [Testing](docs/TESTING.md) — contract test cases for adapter authors, in-memory fakes for applications

`freyr/message-broker-storage-postgresql` (`packages/storage-postgresql/docs/`):

- [Storage](packages/storage-postgresql/docs/STORAGE.md) — the tables, the schema setup, the classes and their wiring
- [Retention](packages/storage-postgresql/docs/RETENTION.md) — outbox partitions, `outbox:maintain`, pg_partman
- [Connection pooling](packages/storage-postgresql/docs/CONNECTION_POOLING.md) — pgbouncer
- [Webhook delivery storage](packages/storage-postgresql/docs/WEBHOOKS.md) — `webhook_deliveries`, the delivery store, its retention, pg_partman, the alert query

`freyr/message-broker-transport-amqp` (`packages/transport-amqp/docs/`):

- [Transport](packages/transport-amqp/docs/TRANSPORT.md) — routing, config classes, the dedicated channel, the publisher, the topology
- [Consumer](packages/transport-amqp/docs/CONSUMER.md) — the consumer, the TTL wait queues, the dead-letter exchange
- [Dead letters](packages/transport-amqp/docs/DEAD_LETTERS.md) — the import of a dead letter queue, the read of `x-death`, the permissions

`freyr/message-broker-webhook-http` (`packages/webhook-http/docs/`):

- [HTTP sender](packages/webhook-http/docs/SENDER.md) — the request, the configuration, the results, the timeouts, the DNS allowance and its known limit, the connections
- [Signature](packages/webhook-http/docs/SIGNATURE.md) — the `webhook-` headers, the secret, the verification by a receiver
- [Network rules](packages/webhook-http/docs/NETWORK.md) — the private network rule, the proxy rule, the `https` rule, no redirects

`freyr/message-broker-ratelimit-redis` (`packages/ratelimit-redis/docs/`):

- [Redis rate limit store](packages/ratelimit-redis/docs/RATE_LIMIT.md) — the client bridges, the key prefix and the hash tag, the server versions, `maxmemory-policy`, the script cache

## License

MIT
