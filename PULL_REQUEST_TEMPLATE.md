## Что изменено
-

## Затронутые репозитории / контракты
- [ ] `tyaga-core` (`@tyaga-app/core`, доменная логика, каталог, миграции)
- [ ] `tyaga-api` (`@tyaga-app/api-core`, CF Workers, D1, Durable Objects, `openapi.yaml`)
- [ ] `tyaga-app` (`@tyaga-app/app`, React PWA, Android Capacitor 8, Playwright E2E)
- [ ] `tyaga-verified-core` (Lean 4, Rust worker `wire-v1`/`wire-v2`, Go shim, diff-оракулы)
- [ ] `tyaga-dev` / `.github` (оркестрация, Docker, CI/CD workflows, профиль организации)
- [ ] `agents` / `docs` (инструкции `AGENTS.md`, Deep Research промпты/отчёты, `docs/INDEX.md`)

## Контракт и совместимость
- [ ] Меняется ли публичный контракт (`@tyaga-app/core`, `@tyaga-app/api-core`, `openapi.yaml`, `wire-v1` / `wire-v2`, схема БД)?
- [ ] Сохранена ли схема локальных sibling-зависимостей (`file:../tyaga-core`, `file:../tyaga-api`)?
- [ ] Если есть изменения схемы БД — добавлена новая SQL-миграция в `drizzle/` без runtime DDL и проверен `npm run check:migrations`?
- [ ] Если затронут `tyaga-verified-core`: TypeScript `BiomechanicalVerifier` остаётся авторитетным в runtime (`VERIFIER_MODE=off|shadow`), в Lean 4 отсутствуют `sorry`/`admit` и используются только стандартные аксиомы?
- [ ] Если есть кардинальные изменения архитектуры, состава репозиториев, CI/CD или инвариантов — обновлён ли [`tyaga-gym/.github`](https://github.com/tyaga-gym/.github)?
- [ ] Если изменение опирается на Deep Research — сохранены ли промпт, отчёт и запись в [`docs/INDEX.md`](https://github.com/tyaga-gym/docs/blob/main/INDEX.md)?

## Проверки (отметьте выполненные для данного PR)
- [ ] **TypeScript / Node** (`tyaga-core`, `tyaga-api`, `tyaga-app`):
  `npm run check:deps && npm run lint && npm run typecheck && npm run typecheck:tests && npm test && npm run build`
- [ ] **Playwright E2E / Visual** (`tyaga-app`):
  `CI=1 npm run test:e2e` / `npm run test:e2e:visual`
- [ ] **Android** (`tyaga-app`):
  `npm run build:android && (cd android && ./gradlew assembleDebug testDebugUnitTest --no-daemon)`
- [ ] **Verifier Sidecar & Lean 4** (`tyaga-verified-core`):
  `cargo fmt --manifest-path worker/Cargo.toml --all -- --check && cargo clippy --manifest-path worker/Cargo.toml --all-targets -- -D warnings && cargo test --manifest-path worker/Cargo.toml --locked`
  `(cd shim && go vet ./... && go test -race ./... && go build -o ../bin/tyaga-verifier-shim .)`
  `(cd lean && lake build) && node tests/diff/run.ts && node tests/diff/lean-oracle.ts --require-ts`
- [ ] **Orchestration / CI** (`tyaga-dev`, `.github`):
  `bash -n scripts/*.sh && make -n up-verifier verify-diff` / `actionlint .github/workflows/*.yml`
