# Zenith Gateway

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/zenith-gateway/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/zenith-gateway/actions/workflows/ci.yml)
![Rust](https://img.shields.io/badge/Rust-Tokio-DEA584?logo=rust&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Асинхронний HTTP API-шлюз і Web Application Firewall (WAF) на **Rust** і **Tokio** з YAML-маршрутизацією, lock-free обмежувачем частоти запитів, перевіркою JWT RBAC та метриками Prometheus.

## Ключові особливості

- **WAF-фільтрація** — перевіряє вхідні запити на сигнатури SQL-ін’єкцій, XSS і path traversal (`src/waf/mod.rs`).
- **Lock-free rate limiter** — атомарні token bucket на базі `AtomicU64` compare-and-swap (`src/limiter/mod.rs`).
- **JWT RBAC** — валідація Bearer-токенів і рольових політик доступу (`src/auth/jwt.rs`).
- **YAML-маршрутизація та метрики** — зіставлення префіксів (`config/gateway.yaml`) та експорт лічильників `/metrics` (`src/metrics/mod.rs`).

---

## Архітектура

```mermaid
flowchart LR
    REQ[HTTP-клієнт] -->|TCP :8000| WAF[WAF-фільтр src/waf]
    WAF --> LIM[CAS Token Bucket src/limiter]
    LIM --> AUTH[JWT RBAC src/auth]
    AUTH --> RTR[Маршрутизатор src/router]
    RTR --> UP[Upstream-сервіси]
```

## Структура проєкту

```text
config/gateway.yaml     # Префікси маршрутів, прапорці auth та правила WAF
src/
  main.rs / lib.rs      # Tokio TCP-слухач і збірка шлюзу
  waf/mod.rs            # Правила SQLi / XSS / path traversal
  limiter/mod.rs        # Lock-free атомарний token bucket
  auth/jwt.rs           # Перевірка JWT та RBAC
  router/mod.rs         # Зіставлення префіксів та проксування
  metrics/mod.rs        # Реєстр метрик
tests/                  # Інтеграційні тести та тести rate-limiter
benches/                # Бенчмарк Criterion
```

## Швидкий старт

```bash
cargo run --release
```

### Docker Compose

```bash
docker compose up --build
```

## Тестування

```bash
cargo test --all
cargo clippy --all-targets -- -D warnings
```

## Ліцензія

[MIT](LICENSE)
