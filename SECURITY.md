# Security Policy

## Reporting a Vulnerability

Пожалуйста, не публикуйте уязвимости в открытых Issues. Используйте GitHub Private Vulnerability Reporting в соответствующем репозитории организации.

## Scope & Research-Preview Disclaimer

- **`tyaga-core`, `tyaga-api`, `tyaga-app`**: основной контур приложения (Cloudflare Workers, D1, Web/Android).
- **`tyaga-verified-core`**: построен на базе [anthropics/rattle](https://github.com/anthropics/rattle) (research preview без аудита безопасности).
  - Не используйте его как единственную границу безопасности для произвольного недоверенного ввода.
  - Запрещено шарить AnTT/Bazel-кэш между доверенными и недоверенными CI job'ами.
  - Всегда запускайте sidecar с `read_only: true`, non-root UID, `cap_drop: [ALL]`, лимитами памяти/CPU и проверенным seccomp allowlist.
  - Сбой или расхождение sidecar обязаны откатываться на TypeScript `BiomechanicalVerifier` (`VERIFIER_MODE=shadow` / `primary-with-fallback`).
