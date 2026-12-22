# Tyaga (`@tyaga-app`)

Русскоязычный дневник силовых тренировок с офлайн-режимом (PWA + Android), облачной синхронизацией на Cloudflare Workers + D1 и формально верифицируемым модулем биомеханических инвариантов на [Rattle](https://github.com/anthropics/rattle).

## Карта репозиториев

| Репозиторий | Назначение | Стек |
| --- | --- | --- |
| [`.github`](https://github.com/tyaga-app/.github) | Профиль организации, reusable GitHub Actions workflows, шаблоны PR/Issues, `SECURITY.md` | GitHub Actions YAML |
| [`tyaga-core`](https://github.com/tyaga-app/tyaga-core) | Доменная логика, типы, валидаторы, каталог упражнений, схема и SQL-миграции (`@tyaga-app/core`) | TypeScript 5.9, Drizzle ORM |
| [`tyaga-api`](https://github.com/tyaga-app/tyaga-api) | Cloudflare Workers API, D1, Durable Objects, Web Push, адаптер к Rattle sidecar (`@tyaga-app/api-core`) | CF Workers, TypeScript, esbuild |
| [`tyaga-app`](https://github.com/tyaga-app/tyaga-app) | Единый React/PWA/Android клиент (Capacitor 8) и Playwright E2E | React 19, Vite 6, Java 21 |
| [`tyaga-verified-core`](https://github.com/tyaga-app/tyaga-verified-core) | Верифицируемый модуль `BiomechanicalVerifier` (`INV-01..INV-15`) + Go HTTP-shim sidecar | Rattle, AnTT, Bazel 9.3.1, Go |
| [`tyaga-dev`](https://github.com/tyaga-app/tyaga-dev) | Оркестратор локального запуска (`docker-compose.yml`, `Makefile`, `repos.lock.json`, publish-скрипты) | Docker Compose, Bash, Make |

## Статус безопасности

`tyaga-verified-core` использует [Rattle](https://github.com/anthropics/rattle) (research preview без аудита безопасности). В продакшене он изолирован как отдельный процесс/sidecar в режиме `shadow` или `primary-with-fallback` — сбой Rattle никогда не блокирует работу приложения.
