# Bootstrap: project docs/ structure

**Скорми этот файл Claude в любом новом или существующем проекте.** Claude прочитает инструкции ниже и развернёт каноническую структуру `docs/` без отсебятины.

---

## Инструкции для Claude

Ты должен **развернуть в текущем проекте каноническую структуру `docs/`**. Действуй строго по этой спецификации — не добавляй ничего сверх описанного, не создавай шаблонов или примеров файлов, не пиши лишних README в подпапках.

### Шаг 0. Проверь контекст

1. Запусти `pwd` и `ls -la` — убедись что ты в корне нужного проекта (есть `.git`, `package.json` / `pyproject.toml` / `go.mod` / etc).
2. Если `docs/` уже существует — **не уничтожай**. Сделай `ls docs/` и читай существующие файлы. Если структура частично совпадает с каноном — дополни недостающее, не трогай существующее. Если структура другая — спроси пользователя: "В `docs/` уже есть <список>. Мигрировать в канон, оставить как есть, или гибрид?"
3. Если проект пустой и без `.git` — спроси, точно ли это нужный проект.

### Шаг 1. Создай структуру

```
docs/
  README.md
  architecture/.gitkeep
  decisions/0001-use-docs-structure.md
  runbook/.gitkeep
  history/.gitkeep
  reports/.gitkeep
  guides/.gitkeep
```

### Шаг 2. Содержимое `docs/README.md`

```markdown
# Project docs

| Where | What | Read when |
|---|---|---|
| [architecture/](architecture/) | How the system works and why | Onboarding, big changes |
| [decisions/](decisions/) | ADRs — recorded decisions (append-only) | "Why did we pick X?" |
| [runbook/](runbook/) | How to operate and fix in prod | 3am incident, oncall |
| [history/](history/) | Post-mortems, incidents, timelines | Pattern-matching new incidents |
| [reports/](reports/) | Dated snapshots (audits, verifies, gate runs) | "What state were we in on date X?" |
| [guides/](guides/) | How-to for repeatable tasks | Deploying, debugging, migrations |

## Naming conventions

| Folder | Filename format | Example |
|---|---|---|
| `architecture/` | `KEBAB-TITLE.md` (add `-YYYY-MM-DD` for versioned snapshots) | `AUTH-FLOW.md`, `VNPA-MULTI-HOMED-2026-05-31.md` |
| `decisions/` | `NNNN-kebab-title.md` (numbered, append-only) | `0042-switch-to-zustand.md` |
| `runbook/` | `SCREAMING-KEBAB.md` | `INCIDENT-RESPONSE.md` |
| `history/` | `YYYY-MM-DD-kebab.md` per incident | `2026-06-18-failover-broken-probe.md` |
| `reports/` | `TITLE-YYYY-MM-DD.md` (date is mandatory — these are snapshots) | `FULL-GATE-RUN-2026-06-12.md` |
| `guides/` | `kebab-verb-noun.md` | `deploy-eu-node.md`, `debug-watchdog.md` |

## Rules

1. **Folder = document type**, not topic. Topic goes in the filename.
2. **Reports always carry a date.** Without one they lie within a month.
3. **ADRs are never edited.** Outdated → write a new ADR with `Supersedes: 0042`.
4. **Runbook ≠ architecture.** Runbook is read at 3am — short commands, no theory. Architecture is read during onboarding.
5. **This README is the map.** When you add a new top-level convention, update the tables above.
```

### Шаг 3. Содержимое `docs/decisions/0001-use-docs-structure.md`

```markdown
# ADR 0001 — Adopt canonical docs/ structure

**Status:** Accepted
**Date:** <today's date in YYYY-MM-DD>

## Context

Project needs a consistent home for architecture, decisions, runbooks,
post-mortems, dated reports, and how-to guides. Without a convention,
documentation drifts into ad-hoc files at the repo root or into
topic-based folders that grow unbounded.

## Decision

Use this structure under `docs/`:

- `architecture/` — how the system works
- `decisions/` — ADRs (this folder, append-only, numbered NNNN)
- `runbook/` — operational guides for prod
- `history/` — post-mortems and incident timelines
- `reports/` — dated snapshots
- `guides/` — how-to for repeatable tasks

Folder = document type. Topic goes in the filename. See `docs/README.md`
for naming conventions and rules.

## Consequences

- Onboarding readers can find things by intent (how to fix vs how it works
  vs why we chose this).
- Reports do not stale silently — the date is in the filename.
- Decision history is preserved by superseding rather than editing ADRs.
- Topic-based folders (`api/`, `frontend/`) are explicitly disallowed.
```

Замени `<today's date in YYYY-MM-DD>` на текущую дату.

### Шаг 4. Финальные проверки

1. `tree docs/` — структура совпадает со спецификацией.
2. Закоммить одним атомарным коммитом:

   ```
   docs: adopt canonical structure (architecture, decisions, runbook, history, reports, guides)

   Adds docs/README.md as the map and docs/decisions/0001 as the
   adopting ADR. Subfolders seeded with .gitkeep.
   ```

3. Скажи пользователю одной строкой: "Готово. `docs/` развёрнут по канону, 6 папок + README + ADR-0001. Дальше — наполняй по мере работы."

### Чего НЕ делать

- ❌ Не создавай примеры файлов (`example.md`, `template.md`) в подпапках
- ❌ Не пиши README.md в каждой подпапке — главный `docs/README.md` уже описывает всё
- ❌ Не создавай топиковые папки (`docs/api/`, `docs/frontend/`)
- ❌ Не добавляй `docs/wip/`, `docs/drafts/`, `docs/old/`, `docs/archive/`
- ❌ Не дублируй в корневом README проекта (тот про код, этот про систему)
- ❌ Не задавай уточняющих вопросов кроме случая из Шага 0 (уже существующий docs/ или пустой проект без git)

### Если пользователь просит варианты

Если пользователь после этого спросит "а можно ещё X / Y / Z" — сначала направь его в существующую папку:
- "API docs?" → `architecture/API-CONTRACT.md`
- "Onboarding?" → `guides/onboarding.md`
- "Roadmap?" → не в `docs/`, это `.planning/` или Issues/Projects
- "Changelog?" → корневой `CHANGELOG.md`, не в `docs/`
