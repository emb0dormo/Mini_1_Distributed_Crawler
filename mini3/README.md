# Mini 3: Micro-Redis Cluster

This project is a Mini 3 distributed Redis-compatible cluster assignment.
The provided Rust/Tokio workspace contains a reference Micro-Redis server and
a black-box cluster checker. The cluster implementation is not present yet.

The intended cluster will contain storage nodes, routers, a coordinator, and
a `cluster-ctl` CLI, using a consistent-hash ring for key ownership and safe
live node additions and removals.

## Run

Requires Rust and Cargo. Docker is optional and provides `redis-cli` on Windows.

From `goms-2026-t1-tools/`:

```bash
cargo build --release
cargo test
```

Start the reference server:

```bash
cargo run -p micro-redis --release -- --port 6379
```

Keep the server running and open a second terminal. Test it with Docker:

```bash
docker run --rm redis:7.4 redis-cli -h host.docker.internal -p 6379 PING
docker run --rm redis:7.4 redis-cli -h host.docker.internal -p 6379 SET greeting hello
docker run --rm redis:7.4 redis-cli -h host.docker.internal -p 6379 GET greeting
```

Press `Ctrl+C` in the server terminal to stop the server.

## Checker

View the checker commands and options:

```bash
cargo run -p mrc-check --release -- --help
```

The checker can test traffic against a running server. To test cluster
membership changes, it also needs running routers, storage nodes, and commands
to start nodes and add or remove them; these components are not implemented yet.
