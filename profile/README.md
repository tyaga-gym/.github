<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tyaga-gym/.github/main/assets/hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/tyaga-gym/.github/main/assets/hero-light.svg" />
  <img alt="Тяга (Tyaga) — русскоязычный дневник силовых тренировок с офлайн-ядром и формальной биомеханикой" src="https://raw.githubusercontent.com/tyaga-gym/.github/main/assets/hero-dark.svg" width="100%" />
</picture>

<br/><br/>

<a href="https://github.com/tyaga-gym/.github/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/tyaga-gym/.github/ci.yml?branch=main&style=flat-square&label=.github%20CI&labelColor=13141a" alt=".github CI" /></a>
<a href="https://github.com/tyaga-gym/tyaga-core/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/tyaga-gym/tyaga-core/ci.yml?branch=main&style=flat-square&label=core%20CI&labelColor=13141a" alt="tyaga-core CI" /></a>
<a href="https://github.com/tyaga-gym/tyaga-api/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/tyaga-gym/tyaga-api/ci.yml?branch=main&style=flat-square&label=api%20CI&labelColor=13141a" alt="tyaga-api CI" /></a>
<a href="https://github.com/tyaga-gym/tyaga-app/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/tyaga-gym/tyaga-app/ci.yml?branch=main&style=flat-square&label=app%20CI&labelColor=13141a" alt="tyaga-app CI" /></a>
<a href="https://github.com/tyaga-gym/tyaga-verified-core/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/tyaga-gym/tyaga-verified-core/ci.yml?branch=main&style=flat-square&label=verifier%20%2B%20lean&labelColor=13141a" alt="tyaga-verified-core CI" /></a>
<a href="https://github.com/tyaga-gym/tyaga-dev/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/tyaga-gym/tyaga-dev/ci.yml?branch=main&style=flat-square&label=ecosystem%20smoke&labelColor=13141a" alt="tyaga-dev CI" /></a>

<br/>

<img src="https://img.shields.io/badge/TypeScript-5.9-3178C6?style=flat-square&labelColor=13141a&logo=typescript&logoColor=white" alt="TypeScript 5.9" />
<img src="https://img.shields.io/badge/React-19-149ECA?style=flat-square&labelColor=13141a&logo=react&logoColor=white" alt="React 19" />
<img src="https://img.shields.io/badge/Android-Capacitor%208-3DDC84?style=flat-square&labelColor=13141a&logo=android&logoColor=black" alt="Capacitor 8 Android" />
<img src="https://img.shields.io/badge/Cloudflare-Workers%20%2B%20D1-F38020?style=flat-square&labelColor=13141a&logo=cloudflare&logoColor=white" alt="Cloudflare Workers + D1" />
<img src="https://img.shields.io/badge/Rust%20%2B%20Go-wire--v1%20%2F%20v2-e2441f?style=flat-square&labelColor=13141a&logo=rust&logoColor=white" alt="Rust and Go Sidecar" />
<img src="https://img.shields.io/badge/Lean%204-v4.37.1%20(0%20sorry)-34c785?style=flat-square&labelColor=13141a" alt="Lean 4 v4.37.1" />
<a href="https://github.com/tyaga-gym/.github/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MITNC--1.0%20(MIT%20%2B%20NO%20CLAUDE)-e2441f?style=flat-square&labelColor=13141a" alt="MIT + NO CLAUDE License (MITNC-1.0)" /></a>
<a href="https://github.com/tyaga-gym/.github/blob/main/SECURITY.md"><img src="https://img.shields.io/badge/Security-Policy-f0a92e?style=flat-square&labelColor=13141a&logo=shield&logoColor=white" alt="Security Policy" /></a>

<br/><br/>

[Архитектура](#архитектура-экосистемы) &nbsp;·&nbsp;
[Карта репозиториев](#карта-полирепо-экосистемы) &nbsp;·&nbsp;
[Формальная верификация](#триада-верификации-и-границы-доверия) &nbsp;·&nbsp;
[Исследования и агенты](https://github.com/tyaga-gym/docs/blob/main/INDEX.md) &nbsp;·&nbsp;
[Быстрый старт](#быстрый-старт-локальной-разработки) &nbsp;·&nbsp;
[Участие и безопасность](#участие-и-безопасность)

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tyaga-gym/.github/main/assets/divider-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/tyaga-gym/.github/main/assets/divider-light.svg" />
  <img alt="" src="https://raw.githubusercontent.com/tyaga-gym/.github/main/assets/divider-dark.svg" width="100%" />
</picture>

## Что такое «Тяга»

**«Тяга» (`@tyaga-gym`)** — русскоязычный дневник силовых тренировок, спроектированный вокруг трёх инженерных принципов:

- **100% Offline-First без деградации.** React 19 PWA и Android-клиент (Capacitor 8) встраивают платформо-независимое ядро `handleApi` поверх `sql.js` + IndexedDB и синхронизируются с Cloudflare D1 через инкрементальную LWW-репликацию и оптимистическую конкурентность.
- **Научная биомеханика, физиология и единое состояние атлета (`tyaga-core v3`).** Детерминированный $O(N)$ DAG (`UnifiedAthleteState` + `ConflictArbiter`) объединяет волновую периодизацию DUP v2/v3, rest-aware авторегуляцию подходов и 4-компонентную телеметрию времени/простоев (`SessionTelemetry`), связку «масса тела × талия × питание ↔ сила» (`BodyweightStrengthCoupling`), **35 анатомических мышц**, **92 кинематических дескриптора** и **918 локализованных записей wger** с сохранением оригинальной атрибуции.
- **Сквозная математическая строгость.** 15 физических/анатомических инвариантов (`INV-01..INV-15`) и правила периодизации формализованы в **Lean 4** (`44` доказанные теоремы без `sorry`/`admit`), продублированы в dependency-free **Rust** CLI-воркере за fail-closed **Go** HTTP-shim и сверяются 3-сторонним дифференциальным оракулом.

---

## Архитектура экосистемы

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tyaga-gym/.github/main/assets/architecture-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/tyaga-gym/.github/main/assets/architecture-light.svg" />
  <img alt="Топология экосистемы Tyaga: клиент, Cloudflare Workers API, доменное ядро, Rust/Go sidecar и формальные доказательства Lean 4" src="https://raw.githubusercontent.com/tyaga-gym/.github/main/assets/architecture-dark.svg" width="100%" />
</picture>
</div>

<details>
<summary>Текстовая схема потоков данных (Mermaid)</summary>

```mermaid
flowchart LR
  App["tyaga-app (React 19 PWA + Android APK)"] -->|"REST / LWW Sync"| API["tyaga-api (Cloudflare Workers + D1 + DO)"]
  App -.->|"offline handleApi (sql.js + IDB)"| Core
  API --> Core["tyaga-core (BiomechanicalVerifier INV-01..15)"]
  API -.->|"waitUntil shadow: POST /v2/verify (off | shadow)"| Shim["tyaga-verified-core / Go HTTP shim (:8788)"]
  Shim -->|"wire-v1 / wire-v2 (--daemon pool)"| Worker["tyaga-verified-core / Rust CLI worker"]
  Lean["Lean 4 v4.37.1 (44 theorems, tyaga-lean-oracle)"] -.->|"3-Way Diff & DRT"| Worker
  Lean -.->|"3-Way Diff & DRT"| Core
```

</details>

---

## Карта полирепо-экосистемы

Один репозиторий — одна чёткая зона ответственности. Локальная связность модулей обеспечивается через `file:../` без монорепо-комбайнов; в CI reusable workflows в [`tyaga-gym/.github`](https://github.com/tyaga-gym/.github) выполняют checkout соседних репозиториев рядом.

| Репозиторий и CI | Зона ответственности и ключевые артефакты | Технологический стек |
| --- | --- | --- |
| [**`.github`**](https://github.com/tyaga-gym/.github)<br/><a href="https://github.com/tyaga-gym/.github/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/tyaga-gym/.github/ci.yml?branch=main&style=flat-square&label=CI&labelColor=13141a" alt=".github CI" /></a> | Профиль организации, reusable CI/CD workflows, шаблоны PR/Issues, `SECURITY.md`, `CONTRIBUTING.md`, `CODEOWNERS` | GitHub Actions · `actionlint` · `gitleaks` |
| [**`tyaga-core`**](https://github.com/tyaga-gym/tyaga-core)<br/><a href="https://github.com/tyaga-gym/tyaga-core/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/tyaga-gym/tyaga-core/ci.yml?branch=main&style=flat-square&label=CI&labelColor=13141a" alt="tyaga-core CI" /></a> | Доменные движки `v3` (`UnifiedAthleteState`, `SessionTelemetry`, `BodyweightStrengthCoupling`, `ConflictArbiter`, `BiomechanicalVerifier` `INV-01..15`, DUP v2/v3, Deload, канонический e1RM), **35** мышц, **92** кинем. профиля, **918** wger RU, **22** SQL-миграции (`@tyaga-app/core`) | TypeScript 5.9 · Drizzle ORM · SQLite/D1 |
| [**`tyaga-api`**](https://github.com/tyaga-gym/tyaga-api)<br/><a href="https://github.com/tyaga-gym/tyaga-api/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/tyaga-gym/tyaga-api/ci.yml?branch=main&style=flat-square&label=CI&labelColor=13141a" alt="tyaga-api CI" /></a> | Cloudflare Workers API, D1-репозитории, Durable Objects (`RestTimerCoordinator`), Web Push VAPID, `handleApi` и `VerifierClient` (`@tyaga-app/api-core`) | Cloudflare Workers · TypeScript · esbuild · Wrangler 4 |
| [**`tyaga-app`**](https://github.com/tyaga-gym/tyaga-app)<br/><a href="https://github.com/tyaga-gym/tyaga-app/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/tyaga-gym/tyaga-app/ci.yml?branch=main&style=flat-square&label=CI&labelColor=13141a" alt="tyaga-app CI" /></a> | Единый PWA и Android-клиент (дизайн-система Tyaga Atelier light/dark), офлайн-база `sql.js`, 8-шардовый Playwright E2E, визуальная регрессия, сборка APK (`@tyaga-app/app`) | React 19 · Vite 6 · Capacitor 8 · Java 21 · Playwright |
| [**`tyaga-verified-core`**](https://github.com/tyaga-gym/tyaga-verified-core)<br/><a href="https://github.com/tyaga-gym/tyaga-verified-core/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/tyaga-gym/tyaga-verified-core/ci.yml?branch=main&style=flat-square&label=CI&labelColor=13141a" alt="tyaga-verified-core CI" /></a> | Формальные доказательства Lean 4 (`44` теоремы, `0 sorry`), zero-dep Rust CLI (`rust-v1` / `rust-v2` `--daemon`), fail-closed Go HTTP-shim (`:8788`), `tyaga-lean-oracle` | Lean 4 (`v4.37.1`) · Rust 2021 · Go 1.24 · Docker |
| [**`tyaga-dev`**](https://github.com/tyaga-gym/tyaga-dev)<br/><a href="https://github.com/tyaga-gym/tyaga-dev/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/tyaga-gym/tyaga-dev/ci.yml?branch=main&style=flat-square&label=CI&labelColor=13141a" alt="tyaga-dev CI" /></a> | Оркестратор локального запуска (`docker-compose.yml`, `Makefile`, `repos.lock.json`), кросс-репо smoke API ↔ Go shim ↔ Rust worker | Docker Compose · Bash · Make |
| [**`agents`**](https://github.com/tyaga-gym/agents) | Единые инструкции для ИИ-агентов ([`AGENTS.md`](https://github.com/tyaga-gym/agents/blob/main/AGENTS.md)): границы полирепо, инварианты контрактов, обязательное архивирование Deep Research и синхронизация `.github` | Markdown · Agent Rules |
| [**`docs`**](https://github.com/tyaga-gym/docs) | База знаний и архив Deep Research ([`INDEX.md`](https://github.com/tyaga-gym/docs/blob/main/INDEX.md)): промпты, дословные отчёты (`tyaga-core v3`, Rust worker), спецификации DUP v2 / биомеханики и калибровочные прогоны | Markdown · Research Archive |

---

## Триада верификации и границы доверия

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tyaga-gym/.github/main/assets/verification-triad-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/tyaga-gym/.github/main/assets/verification-triad-light.svg" />
  <img alt="Триада верификации Tyaga: Lean 4, Rust/Go Sidecar, 3-Way Differential Oracle и Runtime Authority Boundary" src="https://raw.githubusercontent.com/tyaga-gym/.github/main/assets/verification-triad-dark.svg" width="100%" />
</picture>
</div>

> **Инвариантная граница безопасности:** авторитетным runtime-верификатором остаётся TypeScript `BiomechanicalVerifier` в `tyaga-core`. Sidecar `tyaga-verified-core` работает исключительно в опциональном наблюдательном режиме `VERIFIER_MODE=off|shadow` (по умолчанию `off`, вызов через `ExecutionContext.waitUntil` на `POST /v2/verify`): его сбой, таймаут или расхождение только логируются и **никогда не изменяют ответ пользователю**.

- **Формальное ядро (Lean 4 `v4.37.1`, ноль внешних зависимостей):**
  - `16` теорем корректности биомеханики (`TyagaVerifier/Theorems.lean`) для всех **15 инвариантов (`INV-01..INV-15`)**, словаря 35 мышц и 6 пар антагонистов.
  - `28` теорем периодизации и авторегуляции (`TyagaVerifier/PeriodizationTheorems.lean`): целочисленная арифметика (`Nat`/`Int`, без `Float`), биекция `rawWeekStart`, потолок `repCap`, двойственность `assisted_bodyweight`, ограничитель `PW_45`, вето ТМ, Stop-Set и 5-состоячный `restAdvice`.
  - В CI проверяются ноль `sorry`/`admit` и `#print axioms` (допустимы только стандартные `propext`, `Classical.choice`, `Quot.sound`).
- **Сверка реализаций (Differential & Oracle Verification):**
  - `2 048` HTTP differential-кейсов (`1 024` `wire-v1` + `1 024` `wire-v2`) с проверкой SHA-256 бинарника и переиспользования пула `--daemon` воркеров (`workerSpawns <= poolSize`).
  - `1 024` кейса 3-стороннего оракула (`tyaga-lean-oracle` ↔ `tyaga-verifier-worker --daemon` ↔ `BiomechanicalVerifier.ts`) + `3 500+` DRT-кейсов периодизации `P1` (`Lean 4 ↔ TypeScript`).

<details>
<summary>Полный реестр 15 инвариантов биомеханики (INV-01..INV-15)</summary>

| Код | Название инварианта | Политика | Правило |
| --- | --- | --- | --- |
| `INV-01` | `UNKNOWN_MUSCLE_ID` | `auto_correct` | Удаление любых ключей мышц вне замкнутого словаря 35 `ANATOMICAL_MUSCLES_V4` |
| `INV-02` | `ANTAGONIST_CONFLICT` | `hard_reject_retry` | Запрет одновременной первичной активности (`>= 0.7`) антагонистов в 6 суставных парах |
| `INV-03` | `EMPTY_KINEMATICS` | `hard_reject_retry` | Обязательно хотя бы одно суставное действие с весом `>= 0.5` |
| `INV-04` | `BIARTICULAR_RF_INHIBITION` | `auto_correct` | Парадокс Ломбарда: при `hip_extension >= 0.35` и `knee_extension >= 0.5` `rectus-femoris` → `stabilizer (0.0)` |
| `INV-05` | `GASTROC_ACTIVE_INSUFFICIENCY` | `auto_correct` | При `ankle_plantarflexion >= 0.5` и угле колена `>= 65°` `gastrocnemius` → `stabilizer (0.0)`, `soleus` → `primary (1.0)` |
| `INV-06` | `SEATED_HAM_STRETCH` | `auto_correct` | При `knee_flexion >= 0.7`, `hipFlexionDeg >= 60°` и не-укороченной амплитуде `stretchScore = 3` |
| `INV-07` | `TRICEPS_OVERHEAD_LONG_HEAD` | `auto_correct` | При `elbow_extension >= 0.75` и `shoulderFlexionDeg >= 75°` регион `triceps_long_head = 1.0` |
| `INV-08` | `SPINAL_STABILIZATION_REQUIRED` | `auto_correct` | Обязательный стабилизатор `erector-spinae` при `free_standing` и `torsoAngleDeg <= 55°` |
| `INV-09` | `FREE_AXIAL_FLOOR` | `auto_correct` | Для базовых приседов/тяг стоя (`barbell` / `trap_bar`) осевой множитель `axialLoadMultiplier >= 1.0` |
| `INV-10` | `SUPPORTED_AXIAL_CAP` | `auto_correct` | Для тренажёров с упором или направляющими `axialLoadMultiplier <= 0.5` (коррекция к `0.15`) |
| `INV-11` | `IMPOSSIBLE_ANGLES` | `hard_reject_retry` | Конечность всех 6 углов и физиологические границы (`bench ∈ [-30, 90]`, `plane, torso ∈ [0, 90]`) |
| `INV-12` | `WEIGHT_QUANTIZATION` | `auto_correct` | Квантование весов мышц строго в дискретное множество `{1.0, 0.5, 0.0}` |
| `INV-13` | `ROLE_WEIGHT_MISMATCH` | `auto_correct` | Биекция ролей и весов: `primary ↔ 1.0`, `assistant ↔ 0.5`, `stabilizer ↔ 0.0` |
| `INV-14` | `SFR_BOUNDS` | `auto_correct` | Монотонность и границы: `1.0 <= sfrLongLevers <= sfrBase <= 10.0` |
| `INV-15` | `NO_PRIMARY_MUSCLE` | `hard_reject_retry` | Итоговая разметка обязана содержать хотя бы одну мышцу в роли `primary` |

</details>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tyaga-gym/.github/main/assets/divider-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/tyaga-gym/.github/main/assets/divider-light.svg" />
  <img alt="" src="https://raw.githubusercontent.com/tyaga-gym/.github/main/assets/divider-dark.svg" width="100%" />
</picture>

## Быстрый старт локальной разработки

Вся оркестрация живёт в [`tyaga-dev`](https://github.com/tyaga-gym/tyaga-dev):

```bash
mkdir tyaga && cd tyaga
git clone https://github.com/tyaga-gym/tyaga-dev.git
cd tyaga-dev

make doctor         # Проверить Node 24, Rust, Go, Docker и опционально Lean 4 (lake)
make bootstrap      # Склонировать недостающие репо, выполнить npm ci, собрать Rust worker + Go shim
make up             # Поднять API (:8787) + Web (:5173) в Docker Compose (VERIFIER_MODE=off)
```

Дополнительные сценарии проверки:

```bash
make up-verifier    # Полный стек + hardened Rust/Go sidecar (:8788, VERIFIER_MODE=shadow)
make up-node        # Локальный запуск API + Vite без Docker
make test           # Полный прогон линта, typecheck и тестов во всех рабочих репо
make verify-diff    # 2 048 differential-кейсов против реального Go shim + Rust worker
make smoke-verifier # Сквозной smoke: tyaga-api VerifierClient -> Go shim -> Rust worker
```

---

## Участие и безопасность

- **Лицензия:** собственный код и артефакты организации распространяются по **MIT + NO CLAUDE License (`MITNC-1.0`)** — см. [`LICENSE`](https://github.com/tyaga-gym/.github/blob/main/LICENSE); сторонние наборы данных (`wger`) и библиотеки сохраняют свои исходные лицензии.
- **Политика безопасности:** уязвимости нельзя публиковать в открытых Issues — используйте **GitHub Private Vulnerability Reporting**. Подробнее в [`SECURITY.md`](https://github.com/tyaga-gym/.github/blob/main/SECURITY.md).
- **Правила контрибьюции и ИИ-агентов:** архитектурные границы, работа со схемой БД без runtime DDL, требования к PR и локальным проверкам описаны в [`CONTRIBUTING.md`](https://github.com/tyaga-gym/.github/blob/main/CONTRIBUTING.md); единые указания для ИИ-агентов — в [`agents/AGENTS.md`](https://github.com/tyaga-gym/agents/blob/main/AGENTS.md); база Deep Research — в [`docs/INDEX.md`](https://github.com/tyaga-gym/docs/blob/main/INDEX.md).
- **Поддержка и навигация:** [`SUPPORT.md`](https://github.com/tyaga-gym/.github/blob/main/SUPPORT.md) · [`CODE_OF_CONDUCT.md`](https://github.com/tyaga-gym/.github/blob/main/CODE_OF_CONDUCT.md).
