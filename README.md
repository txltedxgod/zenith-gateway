# Zenith Gateway

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/zenith-gateway/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/zenith-gateway/actions/workflows/ci.yml)
![Rust](https://img.shields.io/badge/Rust-Tokio-DEA584?logo=rust&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

An asynchronous HTTP API gateway and Web Application Firewall (WAF) written in **Rust** on **Tokio**, featuring YAML route matching, lock-free atomic rate limiting, JWT RBAC verification, and Prometheus metrics.

## Highlights

- **WAF inspection** — inspects incoming request lines and payloads for SQL injection, XSS, and path traversal signatures (`src/waf/mod.rs`).
- **Lock-free rate limiter** — atomic `AtomicU64` compare-and-swap token buckets per client key (`src/limiter/mod.rs`).
- **JWT RBAC** — validates bearer tokens and route role policies (`src/auth/jwt.rs`).
- **YAML routing & metrics** — prefix-based route table (`config/gateway.yaml`) and `/metrics` counter export (`src/metrics/mod.rs`).

---

## Architecture

```mermaid
flowchart LR
    REQ[HTTP Client] -->|TCP :8000| WAF[WAF Filter src/waf]
    WAF --> LIM[CAS Token Bucket src/limiter]
    LIM --> AUTH[JWT RBAC src/auth]
    AUTH --> RTR[Prefix Router src/router]
    RTR --> UP[Upstream Services]
```

## Project layout

```text
config/gateway.yaml     # Route prefixes, auth flags, and WAF rules
src/
  main.rs / lib.rs      # Tokio TCP listener and gateway wiring
  waf/mod.rs            # SQLi / XSS / path traversal rules
  limiter/mod.rs        # Lock-free atomic token bucket
  auth/jwt.rs           # JWT validation and RBAC checks
  router/mod.rs         # Prefix matching and upstream dispatch
  metrics/mod.rs        # Prometheus-style metrics registry
tests/                  # Integration and rate-limiter test suites
benches/                # Criterion gateway benchmark
```

## Quick start

```bash
cargo run --release
```

### Docker Compose

```bash
docker compose up --build
```

## Testing

```bash
cargo test --all
cargo clippy --all-targets -- -D warnings
```

## License

[MIT](LICENSE)
