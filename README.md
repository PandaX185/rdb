# RDB

A compact Redis-compatible in-memory data store written in C++17. RDB speaks the RESP protocol over a non-blocking `epoll` TCP server, so it works with `redis-cli` and any RESP client, and supports strings, lists, and sets.

## At a glance

| | |
|---|---|
| **Protocol** | RESP (REdis Serialization Protocol) — compatible with `redis-cli` |
| **Networking** | Single-threaded, non-blocking TCP server using `epoll` |
| **Data types** | Strings, lists, sets |
| **Commands** | 14 — `SET`, `GET`, `DEL`, `LPUSH`, `RPUSH`, `LPOP`, `RPOP`, `LLEN`, `LRANGE`, `SADD`, `SREM`, `SISMEMBER`, `SCARD`, `SINTER` |
| **Default port** | 6666 (optional CLI argument) |
| **Runtime deps** | None — C++17 standard library and `libstdc++` |

## Features

- **Strings** — `SET key value`, `GET key`, `DEL key`.
- **Lists** — `LPUSH`, `RPUSH`, `LPOP`, `RPOP`, `LLEN`, and `LRANGE key start end`.
- **Sets** — `SADD`, `SREM`, `SISMEMBER`, `SCARD`, and `SINTER key1 key2`.
- **RESP protocol** — parses RESP command arrays (including inline/bulk strings) and returns standard RESP replies: simple strings, bulk strings, integers, arrays, and errors.
- **Event-driven server** — `epoll` handles many concurrent connections in a single thread without blocking; partial reads are buffered per client and command processing resumes once a full RESP array arrives.
- **Docker image** — multi-stage Alpine build with configurable `SERVER_PORT`.

## Commands

| Command | Arguments | Result |
|---|---|---|
| `SET` | `key value` | Stores a string value |
| `GET` | `key` | Returns the value or nil |
| `DEL` | `key` | Removes a key |
| `LPUSH` / `RPUSH` | `key value [value ...]` | Pushes one or more values onto a list |
| `LPOP` / `RPOP` | `key` | Pops an element or nil |
| `LLEN` | `key` | List length |
| `LRANGE` | `key start end` | Returns a sublist |
| `SADD` / `SREM` | `key member [member ...]` | Adds or removes set members |
| `SISMEMBER` | `key member` | 1 if the member exists, else 0 |
| `SCARD` | `key` | Set cardinality |
| `SINTER` | `key1 key2` | Intersection of two sets |

Errors are returned for wrong argument counts, wrong key types, unknown commands, and non-integer ranges.

## Build and run

Requires CMake and a C++17 compiler.

```bash
mkdir -p build && cd build
cmake ..
make
./rdb            # listens on 6666
./rdb 5555       # custom port
```

### Docker

```bash
docker build -t rdb .
docker run -p 6666:6666 rdb
docker run -p 5555:6666 -e SERVER_PORT=6666 rdb
```

### Try it with redis-cli

```bash
redis-cli -p 6666 SET name rdb
redis-cli -p 6666 GET name
redis-cli -p 6666 RPUSH queue a b c
redis-cli -p 6666 LRANGE queue 0 -1
redis-cli -p 6666 SADD tags leaderboard
redis-cli -p 6666 SISMEMBER tags leaderboard
```

## Architecture

```
main.cpp                # Port parsing (default 6666), server startup
src/net/tcp_server.cpp  # epoll loop, non-blocking sockets, per-client buffers, RESP parsing
src/core/dispatcher.cpp # Command table and argument validation
src/core/store.cpp      # In-memory string / list / set store
include/core/           # Value, command, response, dispatcher, store interfaces
```

**Scope:** RDB is an in-memory store with no persistence, expiration, transactions, or pub/sub. Data lives for the lifetime of the process; multiple databases and replication are not implemented.

## License

MIT — see [LICENSE](LICENSE).
