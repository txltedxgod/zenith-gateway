# Zenith Gateway

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/zenith-gateway/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/zenith-gateway/actions)

An asynchronous edge API gateway and Web Application Firewall (WAF) written in Rust on Tokio and Axum. It combines declarative YAML routing, atomic token-bucket rate limiting, JWT validation, WAF signature filtering, and Prometheus metrics.

![Zenith Gateway Demo](assets/demo.gif)

## Architecture

- **WAF filter (`src/waf/mod.rs`)**: Inspects incoming requests for SQL injection, XSS, and path-traversal signatures.
- **Rate limiter (`src/limiter/mod.rs`)**: Lock-free token bucket built with `AtomicU64` compare-and-swap (`compare_exchange_weak`).
- **Auth (`src/auth/jwt.rs`)**: JWT verification and role-based access checks.
- **Router (`src/router/mod.rs`)**: Prefix matching and upstream forwarding configured via `config/gateway.yaml`.
- **Metrics (`src/metrics/mod.rs`)**: Exposes request and security counters at `/metrics`.

## Quick start

```bash
cargo run --release
```

Or with Docker Compose:

```bash
docker compose up --build
```

## Tests

```bash
cargo test
```

## License

[MIT](LICENSE)
