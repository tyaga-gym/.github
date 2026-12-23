# Tyaga (`@tyaga-gym`)

Русскоязычный дневник силовых тренировок с офлайн-режимом (PWA + Android), облачной синхронизацией на Cloudflare Workers + D1 и опциональным shadow-sidecar проверки ограниченного подмножества биомеханических правил на Rust (`rust-v1`).

## Архитектура

```mermaid
flowchart LR
  App["tyaga-app (React 19 PWA + Android)"] -->|"REST / Sync"| API["tyaga-api (Cloudflare Workers + D1)"]
  App -.->|"offline handleApi"| API
  API --> Core["tyaga-core (BiomechanicalVerifier INV-01..15)"]
  API -.->|"optional shadow (waitUntil, off|shadow)"| Shim["tyaga-verified-core / Go HTTP shim (:8788)"]
  Shim -->|"wire-v1 stdin/stdout (rust-v1)"| Worker["tyaga-verified-core / Rust CLI worker"]
```

## Карта репозиториев

| Репозиторий | Назначение | Стек |
| --- | --- | --- |
| [`.github`](https://github.com/tyaga-gym/.github) | Профиль организации, reusable GitHub Actions workflows, шаблоны PR/Issues, `CODEOWNERS`, `SECURITY.md` | GitHub Actions YAML |
| [`tyaga-core`](https://github.com/tyaga-gym/tyaga-core) | Доменная логика, типы, валидаторы, каталог упражнений, схема и SQL-миграции (`@tyaga-app/core`) | TypeScript 5.9, Drizzle ORM |
| [`tyaga-api`](https://github.com/tyaga-gym/tyaga-api) | Cloudflare Workers API, D1, Durable Objects, Web Push, опциональный shadow-адаптер к sidecar (`@tyaga-app/api-core`) | CF Workers, TypeScript, esbuild |
| [`tyaga-app`](https://github.com/tyaga-gym/tyaga-app) | Единый React/PWA/Android клиент (Capacitor 8) и Playwright E2E | React 19, Vite 6, Java 21 |
| [`tyaga-verified-core`](https://github.com/tyaga-gym/tyaga-verified-core) | Rust wire-v1 worker (`rust-v1`) + fail-closed Go HTTP-shim sidecar (ограниченное подмножество правил; не формальное доказательство) | Rust, Go |
| [`tyaga-dev`](https://github.com/tyaga-gym/tyaga-dev) | Оркестратор локального запуска (`docker-compose.yml`, `Makefile`, `repos.lock.json`, publish-скрипты) | Docker Compose, Bash, Make |

## Статус верификатора

Авторитетным остаётся TypeScript `BiomechanicalVerifier` в `tyaga-core` (все 15 инвариантов). `tyaga-verified-core` работает как отдельный процесс в опциональном наблюдательном режиме `VERIFIER_MODE=off|shadow` (по умолчанию `off`, URL через `VERIFIER_URL`): он сравнивает ограниченную проекцию (3 угла, 1 пара антагонистов, 1 мышца), а его сбой или расхождение никогда не влияют на ответ приложения. Модульные и differential-тесты не являются формальным доказательством.
