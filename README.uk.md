# Zenith Gateway

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/zenith-gateway/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/zenith-gateway/actions)

Асинхронний API-шлюз і Web Application Firewall (WAF) на Rust із використанням Tokio та Axum. Поєднує декларативну YAML-маршрутизацію, атомарний rate limiter, перевірку JWT, WAF-фільтрацію та метрики Prometheus.

![Демо Zenith Gateway](assets/demo.gif)

## Архітектура

- **WAF-фільтр (`src/waf/mod.rs`)**: Перевіряє вхідні запити на сигнатури SQL-ін'єкцій, XSS та path traversal.
- **Обмежувач частоти (`src/limiter/mod.rs`)**: Lock-free token bucket на базі атомарних операцій `AtomicU64` (`compare_exchange_weak`).
- **Автентифікація (`src/auth/jwt.rs`)**: Перевірка JWT-токенів і рольових політик доступу.
- **Маршрутизатор (`src/router/mod.rs`)**: Зіставлення префіксів та проксування до upstream-сервісів за `config/gateway.yaml`.
- **Метрики (`src/metrics/mod.rs`)**: Експортує лічильники запитів і блокувань на `/metrics`.

## Швидкий запуск

```bash
cargo run --release
```

Або через Docker Compose:

```bash
docker compose up --build
```

## Тести

```bash
cargo test
```

## Ліцензія

[MIT](LICENSE)
