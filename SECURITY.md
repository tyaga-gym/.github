# Security Policy

## Reporting a Vulnerability

Пожалуйста, **не публикуйте** отчёты об уязвимостях в публичных Issues, Pull Requests или обсуждениях.

Используйте **GitHub Private Vulnerability Reporting** (`Security` → `Advisories` → `Report a vulnerability`) в соответствующем репозитории организации [`tyaga-gym`](https://github.com/tyaga-gym), чтобы детали проблемы оставались конфиденциальными до выпуска исправления.

## Scope & Architectural Security Boundaries

| Контур | Репозитории | Ключевые гарантии и требования |
| --- | --- | --- |
| **Основное приложение и облачный edge** | `tyaga-core`, `tyaga-api`, `tyaga-app` | Авторитетным runtime-верификатором биомеханики (`INV-01..INV-15`) остаётся TypeScript `BiomechanicalVerifier` в `@tyaga-app/core`. Миграции БД применяются строго через SQL-файлы (`drizzle/`) без runtime DDL. |
| **Hardened Verifier Sidecar** | `tyaga-verified-core` | Dependency-free Rust CLI (`rust-v1`, `rust-v2`, протокол `wire-v1` / `wire-v2`, режим `--daemon`) за fail-closed Go HTTP-shim (`VERIFIER_WORKER_BIN`, ленивый ограниченный пул `VERIFIER_WORKERS`). |
| **Формальная спецификация и оракул** | `tyaga-verified-core` (`lean/`) | Lean 4 `v4.37.1` без внешних зависимостей (`44` доказанные теоремы: 16 биомеханики + 28 периодизации, `0` `sorry`/`admit`, только стандартные аксиомы `propext`, `Classical.choice`, `Quot.sound`). |
| **Контур разработки и CI/CD** | `tyaga-dev`, `.github` | Секрет-сканирование `gitleaks v8.30.1` (open-source CLI, проверка SHA-256), `actionlint v1.7.12`, минимальные `permissions: contents: read` во всех reusable workflows. |

## Verifier Sidecar Disclaimer & Hardening Requirements

1. **Режим изоляции `off | shadow`:** `tyaga-api` поддерживает исключительно `VERIFIER_MODE=off|shadow` (по умолчанию `off`, URL через `VERIFIER_URL`). Вызовы `compareShadow` (`POST /v2/verify`) выполняются через `ExecutionContext.waitUntil`; любой сбой, таймаут, HTTP 503 или расхождение только логируются и **никогда не изменяют** результат TypeScript `BiomechanicalVerifier`.
2. **Обязательный hardening контейнера:** всегда запускайте `tyaga-verified-core` с `--read-only`, non-root UID (`10001:10001`), `--cap-drop ALL`, `--security-opt no-new-privileges`, жёсткими лимитами памяти/CPU и ограниченными буферами stdin/stdout.
3. **Честность формулировок:** теоремы Lean 4 доказывают свойства математической модели `TyagaVerifier.verify` и целочисленной спецификации периодизации. Модульные и differential-тесты (`tests/diff/run.ts`, `tests/diff/lean-oracle.ts`) подтверждают соответствие реализаций, но не заменяют аудит безопасности, криптографии или инфраструктуры.
4. **Атрибуция внешних данных:** записи каталога `wger` в `tyaga-core` сохраняют оригинальные лицензии (CC BY-SA 3.0 / 4.0 / CC0) и атрибуцию; лицензия `MITNC-1.0` (`MIT + NO CLAUDE`) кода приложения не перезаписывает лицензию данных.
