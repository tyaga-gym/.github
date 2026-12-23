## Что изменено
-

## Контракт и совместимость
- [ ] Меняется ли публичный контракт (`@tyaga-app/core`, `@tyaga-app/api-core`, OpenAPI, wire protocol `v1`, миграции БД)?
- [ ] Обновлена ли версия / SemVer при необходимости?
- [ ] Если есть изменения схемы БД — добавлена новая SQL-миграция без runtime DDL и проверен `npm run check:migrations`?
- [ ] Если затронут `tyaga-verified-core` — TypeScript `BiomechanicalVerifier` остаётся авторитетным, а unit/differential-проверки не описываются как формальное доказательство?

## Проверки (указать применимые к репозиторию)
- [ ] TypeScript / Node (`tyaga-core`, `tyaga-api`, `tyaga-app`): `npm run check:deps`, `npm run lint`, `npm run typecheck`, `npm run typecheck:tests`, `npm test`, `npm run build`
- [ ] Verifier sidecar (`tyaga-verified-core`): `cargo fmt --manifest-path worker/Cargo.toml --all -- --check`, `cargo test --manifest-path worker/Cargo.toml --locked`, `cargo build --manifest-path worker/Cargo.toml --release --locked`, `go vet ./...`, `go test -race ./...`, `node tests/diff/run.ts`
- [ ] Orchestration (`tyaga-dev`): `bash -n scripts/*.sh`, `make -n up-verifier verify-diff`
