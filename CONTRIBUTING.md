# Руководство контрибьютора (`@tyaga-gym`)

Спасибо за интерес к развитию **«Тяги»**! Экосистема организована как набор сфокусированных полирепозиториев с жёсткими границами ответственности.

## 1. Карта репозиториев (1 репо = 1 зона ответственности)

| Репозиторий | Что меняется здесь | Что НЕльзя сюда тянуть |
| --- | --- | --- |
| `tyaga-core` | Доменные движки (`BiomechanicalVerifier`, DUP v2/v3, Deload, e1RM), типы, каталог, SQL-миграции | Зависимости на Cloudflare Workers, DOM/React, HTTP-клиенты |
| `tyaga-api` | Cloudflare Workers, D1-репозитории, Durable Objects, `handleApi`, `VerifierClient` | Прямой запуск Rust/Go-бинарников внутри Worker |
| `tyaga-app` | React 19 UI, PWA, Capacitor 8 Android, `sql.js`, Playwright E2E | Прямые обращения к `tyaga-verified-core` или обход `@tyaga-app/core` |
| `tyaga-verified-core` | Lean 4 доказательства, Rust CLI worker (`wire-v1`/`v2`), Go HTTP-shim, diff-оракулы | Внешние crate/Go-зависимости в worker/shim, `sorry`/`admit` в Lean |
| `tyaga-dev` | `docker-compose.yml`, `Makefile`, `repos.lock.json`, bootstrap/smoke-скрипты | Продуктовый код приложения |
| `agents` | Единые инструкции для ИИ-агентов (`AGENTS.md`): границы, инварианты, протоколы | Продуктовый код или дублирование `package.json` |
| `docs` | Архив Deep Research (`INDEX.md`, промпты, отчёты), спецификации домена и эксперименты | Исполняемый код приложения |
| `.github` | Профиль организации, reusable CI/CD workflows, шаблоны и политики | Код конкретного пакета |

## 2. Локальный запуск всей экосистемы

```bash
git clone https://github.com/tyaga-gym/tyaga-dev.git
cd tyaga-dev
make doctor     # проверка Node 24, Rust, Go, Docker, (опционально) Lean 4
make bootstrap  # клонирование всех репо рядом и установка зависимостей
make test       # полный прогон проверок во всех репозиториях
```

**Важно про локальные зависимости:** `tyaga-api` и `tyaga-app` подключают соседние пакеты через `file:../tyaga-core` и `file:../tyaga-api`. Сохраняйте структуру каталогов и не заменяйте `file:../` на временные реестры или локальные абсолютные пути.

## 3. Инженерные стандарты и инварианты

- **Без runtime DDL:** любые изменения схемы SQLite/D1 оформляются новой миграцией в `tyaga-core/drizzle/` и проверяются через `npm run check:migrations`.
- **Авторитетность верификатора:** TypeScript `BiomechanicalVerifier` в `tyaga-core` остаётся единственным источником истины в runtime; `tyaga-verified-core` работает только в `VERIFIER_MODE=off|shadow`.
- **Строгость Lean 4:** любые изменения в `lean/TyagaVerifier/` не должны содержать `sorry`/`admit`, должны компилироваться без предупреждений и использовать только стандартные аксиомы (`propext`, `Classical.choice`, `Quot.sound`).
- **Лицензирование (`MITNC-1.0`) и внешние данные:** собственный код и документация организации распространяются под лицензией **MIT + NO CLAUDE License (`MITNC-1.0`, `LicenseRef-MITNC-1.0`)** — см. [`LICENSE`](LICENSE). Не удаляйте поля атрибуции, URL источников и CC BY-SA / CC0 лицензии из `tyaga-core/data/`, а также `THIRD_PARTY_NOTICES.md`.
- **Нулевая терпимость к предупреждениям:** `eslint . --max-warnings=0`, `tsc --noEmit`, `cargo clippy -- -D warnings`, `go vet ./...`, `go test -race ./...`, `actionlint`.
- **Документирование исследований и работа агентов:** все Deep Research промпты и дословные отчёты сохраняются в [`tyaga-gym/docs`](https://github.com/tyaga-gym/docs) и регистрируются в [`docs/INDEX.md`](https://github.com/tyaga-gym/docs/blob/main/INDEX.md). Единые указания для ИИ-агентов поддерживаются в [`tyaga-gym/agents`](https://github.com/tyaga-gym/agents/blob/main/AGENTS.md).
- **Актуальность `.github`:** при кардинальных изменениях архитектуры, состава репозиториев, инвариантов верификации или CI/CD необходимо синхронно обновить, проверить и запушить [`tyaga-gym/.github`](https://github.com/tyaga-gym/.github).

## 4. Перед открытием Pull Request

1. Оформите PR по единому шаблону ([`PULL_REQUEST_TEMPLATE.md`](PULL_REQUEST_TEMPLATE.md)).
2. Убедитесь, что локальные тесты и линтинг зелёные в затронутом репозитории (и зависимых репозиториях при изменении публичных контрактов).
3. Если меняется публичный контракт (`@tyaga-app/core`, `openapi.yaml`, `wire-v1`/`wire-v2`, миграции) — сначала обсудите изменения через шаблон **Architecture RFC**.
