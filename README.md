<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tyaga-gym/.github/main/assets/hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/tyaga-gym/.github/main/assets/hero-light.svg" />
  <img alt="Тяга (Tyaga) — Organization Control Plane & Reusable CI/CD" src="https://raw.githubusercontent.com/tyaga-gym/.github/main/assets/hero-dark.svg" width="100%" />
</picture>

<br/><br/>

<a href="https://github.com/tyaga-gym/.github/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/tyaga-gym/.github/ci.yml?branch=main&style=flat-square&label=CI%20Validation&labelColor=13141a" alt="CI Validation" /></a>
<img src="https://img.shields.io/badge/actionlint-v1.7.12%20(sha256)-4ab8e8?style=flat-square&labelColor=13141a" alt="actionlint v1.7.12" />
<img src="https://img.shields.io/badge/gitleaks-v8.30.1%20(sha256)-e2441f?style=flat-square&labelColor=13141a" alt="gitleaks v8.30.1" />
<img src="https://img.shields.io/badge/Dependabot-weekly%20grouped-f0a92e?style=flat-square&labelColor=13141a" alt="Dependabot" />
<a href="LICENSE"><img src="https://img.shields.io/badge/License-MITNC--1.0%20(MIT%20%2B%20NO%20CLAUDE)-e2441f?style=flat-square&labelColor=13141a" alt="MIT + NO CLAUDE License (MITNC-1.0)" /></a>
<a href="https://github.com/tyaga-gym"><img src="https://img.shields.io/badge/Org%20Profile-tyaga--gym-f5f4f0?style=flat-square&labelColor=13141a" alt="tyaga-gym Organization" /></a>

</div>

---

# `tyaga-gym/.github` — Control Plane и общие стандарты организации

Специальный служебный репозиторий организации [**`@tyaga-gym`**](https://github.com/tyaga-gym). Отвечает за:

1. **Витрину организации** ([`profile/README.md`](profile/README.md) и адаптивные SVG-ассеты [`assets/`](assets/)), автоматически отображаемую на главной странице [`github.com/tyaga-gym`](https://github.com/tyaga-gym).
2. **Единые community health и governance файлы**, наследуемые всеми репозиториями организации при отсутствии локального переопределения.
3. **Reusable GitHub Actions workflows** ([`.github/workflows/`](.github/workflows/)), обслуживающие весь полирепо-контур (`tyaga-core`, `tyaga-api`, `tyaga-app`, `tyaga-verified-core`, `tyaga-dev`, а также governance для `agents` и `docs`).

---

## Структура репозитория

| Путь | Назначение | Область действия |
| --- | --- | --- |
| [`profile/README.md`](profile/README.md) | Публичный профиль организации и карта архитектуры | Страница [`github.com/tyaga-gym`](https://github.com/tyaga-gym) |
| [`assets/`](assets/) | Двухтемные (`-dark.svg` / `-light.svg`) векторные схемы и баннеры | Org Profile & Root README |
| [`LICENSE`](LICENSE) | Лицензия **MIT + NO CLAUDE (`MITNC-1.0`, `LicenseRef-MITNC-1.0`)** | Этот репозиторий (и стандарт для всех проектов) |
| [`SECURITY.md`](SECURITY.md) | Политика раскрытия уязвимостей, контракт sidecar и границы верификации | Вся организация |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Архитектурные инварианты, схема `file:../` и требования к PR | Вся организация |
| [`SUPPORT.md`](SUPPORT.md) | Навигация по баг-репортам, RFC и локальной диагностике | Вся организация |
| [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) | Кодекс поведения участников сообщества (Contributor Covenant) | Вся организация |
| [`CODEOWNERS`](CODEOWNERS) | Обязательные ревьюеры по умолчанию (`* @princeofscale`) | Вся организация |
| [`PULL_REQUEST_TEMPLATE.md`](PULL_REQUEST_TEMPLATE.md) | Чек-лист контрактов, БД-миграций и проверок для PR | Вся организация |
| [`ISSUE_TEMPLATE/`](ISSUE_TEMPLATE/) | Формы `bug.yml`, `feature.yml`, `rfc.yml` и навигатор `config.yml` | Вся организация |
| [`.github/workflows/`](.github/workflows/) | Внутренняя валидация `.github` + 6 переиспользуемых workflow | Все репозитории экосистемы (`8` репо) |
| [`.github/dependabot.yml`](.github/dependabot.yml) | Еженедельные групповые обновления GitHub Actions | Этот репозиторий |

---

## Матрица Reusable Workflows

Все переиспользуемые workflow работают с минимальными правами (`contents: read`, с повышением до `packages: write` только при публикации GHCR-образа) и проверяются через `actionlint`.

| Workflow | Назначение и вызывающие репо | Контракт (`inputs` / `secrets`) |
| --- | --- | --- |
| [`node-ci.yml`](.github/workflows/node-ci.yml) | **Вызывают:** `tyaga-core`, `tyaga-api`, `tyaga-app`<br/>Lint, `tsc`, test-typecheck, `check:deps`, `check:migrations`, unit-тесты, сборка + `gitleaks` | **Inputs:** `node_version` (`"24"`), `repo_dir` (`"."`), `checkout_core`, `checkout_api`, `run_migrations_check`, `run_typecheck_tests`, `run_build`, `run_deps_check`<br/>**Secrets:** `ORG_READ_TOKEN` *(opt)* |
| [`playwright-e2e.yml`](.github/workflows/playwright-e2e.yml) | **Вызывает:** `tyaga-app`<br/>Предсборка `dist/` + 8 параллельных E2E-шардов + визуальная регрессия Chromium | **Inputs:** `shards` (`8`)<br/>**Secrets:** `ORG_READ_TOKEN` *(opt)* |
| [`android-ci.yml`](.github/workflows/android-ci.yml) | **Вызывает:** `tyaga-app`<br/>Java 21 + Android SDK 36, `build:android`, `./gradlew assembleDebug testDebugUnitTest` | **Secrets:** `ORG_READ_TOKEN` *(opt)* |
| [`verifier-verify.yml`](.github/workflows/verifier-verify.yml) | **Вызывает:** `tyaga-verified-core`<br/>Rust (`fmt`, `clippy`, `test`, `release`), Go (`vet`, `test -race`), Lean 4 (`lake build`, `0 sorry`, `#print axioms`, `tyaga-lean-oracle`), `2 048` diff-кейсов, hardened `linux/amd64` контейнер | **Inputs:** `image_name` *(req)*, `push_image` (`false`), `runner_label` (`ubuntu-latest`), `run_lean_proofs` (`true`) |
| [`cf-deploy.yml`](.github/workflows/cf-deploy.yml) | **Вызывает:** `tyaga-api`<br/>Сборка `core` + `api` + статики `tyaga-app` и `wrangler deploy` (`--dry-run` или live) | **Inputs:** `environment` *(req)*, `wrangler_config` *(req)*, `dry_run` (`true`), `include_app_assets` (`true`)<br/>**Secrets:** `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`, `ORG_READ_TOKEN` *(opt)* |
| [`ecosystem-smoke.yml`](.github/workflows/ecosystem-smoke.yml) | **Вызывает:** `tyaga-dev`<br/>Кросс-репо checkout (`dev` + `core` + `api` + `verified-core`) и живой smoke `VerifierClient -> Go shim -> Rust worker` | **Inputs:** `node_version` (`"24"`), `go_version` (`"1.24"`)<br/>**Secrets:** `ORG_READ_TOKEN` *(opt)* |
| [`ci.yml`](.github/workflows/ci.yml) | **Вызывает:** `.github`<br/>Внутренний CI репозитория: `actionlint v1.7.12`, парсинг YAML и проверка SVG/ссылок | — |

### Кросс-репо checkout (`file:../`) и безопасность цепочки поставок

- **Соседние зависимости:** пакеты `@tyaga-app/core` и `@tyaga-app/api-core` подключаются через `file:../tyaga-core` и `file:../tyaga-api`. Reusable workflows автоматически клонируют недостающие соседние репозитории в одном workspace. Для приватных репозиториев достаточно задать org-секрет `ORG_READ_TOKEN` (fine-grained read-only); для публичных используется `github.token`.
- **Детерминированные security-бинарники:** `actionlint v1.7.12` и open-source CLI `gitleaks v8.30.1` загружаются с проверкой **SHA-256 контрольной суммы**, без проприетарных плагинов.
- **Hardened container smoke-gate:** в `verifier-verify.yml` собранный образ проверяется в режиме `--read-only --user 10001:10001 --cap-drop ALL --security-opt no-new-privileges --memory 512m` с живыми запросами `GET /healthz`, `POST /v1/verify`, `POST /v2/verify` и полным прогоном `tests/diff/run.ts`.

---

## Локальная валидация перед пушем

```bash
# 1. Проверка синтаксиса GitHub Actions (требуется actionlint)
actionlint .github/workflows/*.yml

# 2. Проверка всех YAML-файлов
ruby -ryaml -e '
  Dir.glob("**/*.{yml,yaml}", File::FNM_DOTMATCH)
    .reject { |f| f.start_with?(".git/") || f.include?("/.git/") }
    .sort.each { |f| YAML.safe_load_file(f, aliases: true); puts "OK #{f}" }
'

# 3. Проверка XML-валидности всех SVG-ассетов
python3 -c '
import glob, xml.etree.ElementTree as ET
for p in sorted(glob.glob("assets/*.svg")):
    root = ET.parse(p).getroot()
    assert root.tag.endswith("svg") and root.attrib.get("viewBox"), f"Bad SVG: {p}"
    print("OK", p)
'
```
