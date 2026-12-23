# Security Policy

## Reporting a Vulnerability

Пожалуйста, не публикуйте уязвимости в открытых Issues. Используйте GitHub Private Vulnerability Reporting в соответствующем репозитории организации.

## Scope & Verifier Disclaimer

- **`tyaga-core`, `tyaga-api`, `tyaga-app`**: основной контур приложения (Cloudflare Workers, D1, Web/Android). Авторитетным верификатором биомеханики остаётся TypeScript `BiomechanicalVerifier`.
- **`tyaga-verified-core`**: sidecar с dependency-free Rust CLI (`rust-v1`, wire-v1) за fail-closed Go HTTP-shim (`VERIFIER_WORKER_BIN`).
  - Проверяет ограниченную фиксированную проекцию (3 угла, 1 пара антагонистов, 1 мышца); модульные и differential-тесты **не являются формальным доказательством** и не заменяют аудит безопасности.
  - Всегда запускайте sidecar с `read_only: true`, non-root UID, `cap_drop: [ALL]`, `no-new-privileges`, лимитами памяти/CPU и ограниченными буферами.
  - `tyaga-api` поддерживает только `VERIFIER_MODE=off|shadow` с `VERIFIER_URL`: сбой, таймаут или расхождение sidecar только логируются и никогда не изменяют ответ TypeScript `BiomechanicalVerifier`.
