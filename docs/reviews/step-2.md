# Шаг 2 — Каркас

Статус: исправлено по замечанию ревью Codex (npm в CI), готов к повторному ревью. Не принят.

## Что сделано

- npm workspaces с одним `package-lock.json`: `apps/api` (Fastify) и `apps/web` (React + Vite). Функций бронирования нет.
- API: фабрика `buildApp()` и маршрут `GET /api/health` → `200 {"status":"ok"}` по спецификации; `server.ts` только запускает сервер.
- UI: одна страница с заголовком «Календарь звонков» и пометкой, что это каркас. Dev-сервер Vite проксирует `/api` на API.
- Проверки: oxfmt (`--check`), Oxlint (`--deny-warnings`, плагины typescript/unicorn/oxc/import/react/jsx-a11y/vitest, категории correctness/suspicious/perf = error), tsc strict (`tsconfig.base.json` + `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes` и др.), Knip, Vitest.
- Единая команда `npm run check`; CI `.github/workflows/check.yml` на каждый push и pull_request: `npm ci` → `npm run check` → `npm run build`.
- `/init` выполнен: в CLAUDE.md добавлен обязательный заголовок, импорт `@AGENTS.md` и прежние строки сохранены. Реальные команды, структура и правило про линтер записаны в AGENTS.md, ограничения не тронуты.
- README: заполнены «Стек», «Установка», «Использование». Badge и служебные разделы сохранены.
- ADR 0001: отмечено отклонение «ESLint → Oxlint/oxfmt/Knip», выбор TS 6 и Node 22.19.0 (требует ревью).

## Версии и совместимость

Проверено через `npm view <pkg> version engines peerDependencies` до установки.

| Пакет | Версия | Engines / peer | Совместимо с Node 22.19.0 |
| --- | --- | --- | --- |
| vite | 8.4.5 | ^20.19 \|\| >=22.12 | да |
| @vitejs/plugin-react | 6.4.0 | vite ^8 | да |
| fastify | 5.12.10 | LTS-таблица: Node 20, 22 | да |
| typescript | 6.0.3 | — | да |
| vitest | 5.1.2 | ^22.12 | да |
| jsdom | 29.1.1 | ^22.13 (30+ требует ^22.22.2) | да |
| oxlint / oxfmt / knip | 1.99.0 / 0.84.0 / 6.57.0 | ^20.19 \|\| >=22.12 | да |
| react, react-dom | 19.3.1 | — | да |
| @testing-library/react / dom | 16.3.3 / 10.4.2 | >=18 | да |
| tsx / concurrently / @types/node | 4.23.16 / 10.1.0 / 22.20.8 | >=18 / >=22 / — | да |
| @typespec/compiler, http, openapi3 (T01, не установлены) | 1.19.0 | >=22.0.0 | да |
| @hey-api/openapi-ts (T01, не установлен) | 0.99.0 | >=22.18.0, peer typescript >=5.5.3 | да |

Закрепление: `.nvmrc` = 22.19.0, `engines.node` = `>=22.19.0 <23`, npm 11.18.0 (`engines.npm` = `>=11.18.0 <12`; engines npm 11.18.0: `^20.17.0 || >=22.9.0`), `.npmrc`: `engine-strict=true`, `save-exact=true`. Установка прошла без EBADENGINE; engines не игнорировались.

TypeSpec и Hey API на этом шаге не ставились: контракт и SDK относятся к T01 (шаг 6). Совместимость проверена по engines, работа генераторов — нет.

## Исправление после ревью Codex

Замечание: в Node 22.19.0 встроен npm 10.9.3, проект требует npm ≥ 11 при `engine-strict=true`, поэтому чистый CI упадёт на `npm ci` с `EBADENGINE`.

Сделано:

- `.github/workflows/check.yml`: после `setup-node` добавлены шаги `npm install --global npm@11.18.0` и `npm --version`, затем `npm ci`.
- `package.json`: `engines.npm` = `>=11.18.0 <12` вместо `>=11`.
- AGENTS.md и README: точная версия npm 11.18.0 и команда обновления перед `npm ci`.

Проверка на копии манифестов и lockfile в scratch-папке (рабочий `node_modules` не трогал; глобальный npm системы не менялся, вместо `-g` в систему — `--prefix` во временную папку):

| Шаг | Команда | Exit code |
| --- | --- | --- |
| Воспроизведение | `npx npm@10.9.3 ci` | 1, `EBADENGINE`, `Required: {"node":">=22.19.0 <23","npm":">=11"}` |
| Обновление npm из папки с `engine-strict` | `npx npm@10.9.3 install --global --prefix <tmp> npm@11.18.0` | 0 |
| Установка | `<tmp>/bin/npm ci` (версия 11.18.0) | 0, без EBADENGINE |

В репозитории после правок: `npm ci` — 0, `npm run check` — 0, `npm run build` — 0, `git diff --check` — 0, `hexlet-check.yml` не изменён.

Это симуляция последовательности CI на macOS, а не запуск GitHub Actions. На раннере ubuntu-latest не проверено.

## Принятые инструменты (dev-guardrails)

Прочитаны README, `docs/patterns.md` и `research/stack-javascript.md` репозитория mokevnin/dev-guardrails (сейчас называется dev-quality-gates).

- Взяты: Oxlint + oxfmt (рекомендация для JS/TS), TypeScript `tsc --noEmit` со `strict`, Knip. Из patterns: одна агрегирующая команда `check`, которую вызывает CI; правило для агентов «не отключать правила линтера» — в AGENTS.md. Генерационный gate (`git status --porcelain` после генерации) появится вместе с генерацией в T01.
- Не взяты сейчас: dependency-cruiser, syncpack (два пакета, один lockfile), StrykerJS, jactionlint, commitlint, hk-хуки, axe-core (появится вместе с Playwright), Renovate, OSV-Scanner. Решение можно пересмотреть на ревью.
- mise не используется: его нет на машине, ТЗ разрешает npm scripts и закреплённый Node.
- Отклонение от ADR: вместо ESLint — Oxlint. В research dev-guardrails ESLint 10 тоже назван вариантом по умолчанию, а Oxlint — вторым уровнем; в актуальном списке README рекомендован Oxlint. Для React без шаблонов Vue/Svelte разница несущественна.
- Отключено одно правило: `react/react-in-jsx-scope`. Оно нужно только для классического JSX-рантайма, а здесь `"jsx": "react-jsx"`. Причина записана в `.oxlintrc.json`.
- oxfmt не проверяет `*.md`, `docs/**`, `.claude/**`, `skills-lock.json` и `hexlet-check.yml`: это подготовка Codex и служебные файлы, их не переформатируем.

## Критерии приёмки

| Критерий | Итог | Доказательство |
| --- | --- | --- |
| Минимальные backend и frontend без бронирования | выполнено | `apps/api`, `apps/web` |
| Реальный HTTP smoke test | выполнено | `apps/api/test/health.test.ts`: `listen` на порту 0, `fetch` → 200, JSON `{status:"ok"}`; плюс 404 для неизвестного пути |
| Линтеры | выполнено | `npm run format:check`, `npm run lint` |
| Strict typecheck | выполнено | `npm run typecheck` в обоих пакетах |
| Тестовый runner | выполнено | Vitest: API (node) и UI (jsdom + Testing Library) |
| Сборка | выполнено | `npm run build` |
| Одна команда `npm run check` | выполнено | exit 0 |
| GitHub Actions на каждый push | файл есть, не проверен | `.github/workflows/check.yml`; push запрещён, запуск в CI не выполнялся |
| Закреплённый Node и lockfile | выполнено | `.nvmrc`, engines, `package-lock.json`, `npm ci` exit 0 |
| /init, AGENTS.md с реальными командами | выполнено | AGENTS.md «Окружение и команды», «Структура» |
| release-please не подключён | выполнено | — |

## Команды и результаты

| Команда | Exit code | Что проверено |
| --- | --- | --- |
| `npm ci` | 0 | установка из lockfile с engine-strict |
| `npm run format:check` | 0 | формат |
| `npm run lint` | 0 | oxlint без замечаний |
| `npm run typecheck` | 0 | tsc strict в api и web |
| `npm run knip` | 0 | нет неиспользуемых файлов и зависимостей |
| `npm run test` | 0 | api: 2 теста, web: 1 тест |
| `npm run check` | 0 | всё вместе (последний прогон после правок README/ADR) |
| `npm run build` | 0 | `apps/api/dist/{app,server}.js`, `apps/web/dist/index.html` + assets |
| `npm run test -w @call-calendar/api -- test/health.test.ts -t "responds 200"` | 0 | команда запуска одного теста из AGENTS.md (1 passed, 1 skipped) |
| `PORT=3917 node apps/api/dist/server.js` + `curl /api/health` | 0 | собранный API: `HTTP/1.1 200`, `application/json`, `{"status":"ok"}` |
| `vite --port 5917` + `curl http://localhost:5917/` и `/api/health` | 0 | UI 200, `<title>Календарь звонков</title>`; прокси к API 200 |
| `npm run dev` + curl api:3000, web:5173, web/api/health | 0 | обе части в dev-режиме, все ответы 200 |

Проверка, что проверки умеют падать (ошибки вносились временно и удалены):

| Внесённая ошибка | Команда | Exit code |
| --- | --- | --- |
| `const x: number = "s"` | typecheck web | 2 |
| `a == NaN` | oxlint `--deny-warnings` | 1 |
| неотформатированный файл | oxfmt `--check` | 1 |
| health возвращает `"broken"` | test api | 1 |

После восстановления `npm run check` — exit 0.

Отклонение в ходе работы: по ошибке выполнил лишнюю команду `npm install -w @call-calendar/web lodash-es@4.17.21 --no-save`. В `package.json` и `package-lock.json` lodash не попал (grep → 0); после `npm prune` и `npm ci` его нет и в `node_modules`.

## Изменённые файлы

Новые: `package.json`, `package-lock.json`, `.nvmrc`, `.npmrc`, `.gitignore`, `tsconfig.base.json`, `.oxlintrc.json`, `.oxfmtrc.json`, `knip.json`, `.github/workflows/check.yml`, `apps/api/**` (package.json, tsconfig.json, tsconfig.build.json, vitest.config.ts, src/app.ts, src/server.ts, test/health.test.ts), `apps/web/**` (package.json, tsconfig.json, vite.config.ts, index.html, src/main.tsx, src/App.tsx, test/App.test.tsx), `docs/reviews/step-2.md`.

Изменённые: README.md, AGENTS.md, CLAUDE.md, docs/adr/0001-proposed-implementation.md. При исправлении: `.github/workflows/check.yml`, `package.json`, AGENTS.md, README.md, этот отчёт.

Не тронуты: `.github/workflows/hexlet-check.yml` (`git diff --quiet` → 0), `.github/workflows/README.md`.

## Ограничения

- Git: коммитов и push нет, всё в рабочем дереве.
- CI: workflow не запускался (push запрещён). Его работу на GitHub не проверял; шаг обновления npm проверен только симуляцией.
- Node 22.19.0 — системная версия, свежее неё на машине нет. Последний 22.x — 22.24.0. Свежие пакеты уже требуют ≥ 22.22 (jsdom 30+, react-router 8, npm-run-all2), поэтому выбраны совместимые версии. Рекомендация для ревью: обновить Node до актуальной 22.x или 24 LTS и поднять пин. Глобально ничего не устанавливал.
- npm 11 не выполнил install-скрипты `esbuild` (postinstall, через tsx) и `fsevents`, потому что они не разрешены в allowScripts. Я их не разрешал: tsx, сборка и тесты работают без них. В CI на Linux fsevents не нужен; поведение esbuild без postinstall в CI не проверено.
- Vite dev-сервер слушает `localhost` (на этой машине IPv6 `::1`), а не 127.0.0.1.

## Что не проверено

- Запуск `check.yml` в GitHub Actions.
- Работа TypeSpec и Hey API (не установлены до T01).
- Браузерный тест (Playwright появится на шаге 6).
