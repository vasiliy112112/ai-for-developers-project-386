# Шаг 6 — реализация T01–T08: отчёт для ревью Codex

Дата отчёта: 2026-12-23. Тогда ветка `main` была на `d87809d`, а реализация лежала незакоммиченной. Ниже описан этот день. Публикация 2026-12-24 вынесена в конец, в раздел «После публикации».

## Режим работы

- `/implement-spec` рассчитан на worktree, ветки, коммиты и параллельных исполнителей. Разрешения на коммиты и ветки нет, поэтому выбран безопасный режим: тикеты T01→T08 выполнялись последовательно в текущем рабочем дереве, без веток, worktree, коммитов и субагентов-исполнителей.
- Субагенты использовались только для чтения: справка по release-please-action и два независимых ревью (стандарты и ТЗ) в конце.
- Перед началом исправлен устаревший статус в `docs/adr/0001-proposed-implementation.md`: ADR принят, решения шагов 2, 4 и 5 подтверждены.
- Статусы T01–T08 в `docs/tickets/` переведены в «готов к ревью». Статус «принят» ставит пользователь после ревью.
- Шаг 7 (T09, деплой) не начинался.

## Что сделано по тикетам

| Тикет | Результат |
| --- | --- |
| T01 | `packages/contract`: TypeSpec 1.19.0 → OpenAPI 3.1 → Hey API 0.99.0. UI получает SDK и fetch-клиент, сервер — типы, схемы zod и `RouteHandlers` для Fastify. `npm run generate` — одна команда. `generate:check` (`scripts/check-generated.mjs`) ловит изменённые, удалённые и **новые** файлы в трёх генерируемых путях. Пути и порядок изменений записаны в AGENTS.md. Цепочка end-to-end проверена: UI → SDK → API → ответ по OpenAPI. |
| T02 | Создание типа владельцем (`/owner/event-types`): проверки на клиенте и сервере, 409 для занятого id, список созданных типов. |
| T03 | Каталог гостя (`/book`) и календарь (`/book/:id`): 14 дней из `GET /api/booking-window`, день хранится в `?date=`, свободные слоты, пояс Europe/Moscow указан явно. |
| T04 | Бронирование: проверки окна, сетки, рабочих часов и пересечения с бронированиями любых типов. `tryAddBooking` синхронно проверяет и вставляет. При 409 UI сохраняет форму, обновляет слоты и показывает alert. |
| T05 | Предстоящие встречи владельца (`/owner/bookings`): все типы, по возрастанию начала, с названием типа. |
| T06 | Playwright (`e2e/booking.spec.ts`) работает на собранном приложении, booking API не мокается. Сценарий: владелец создаёт типы 60 и 30 → гость бронирует → подтверждение → встречу видит владелец; слот исчезает у другого типа. Отдельно: устаревший выбор слота даёт 409, форма сохраняется, повторная запись проходит; прямые заходы на вложенные маршруты. `check` включает `test:e2e`. Эксперимент чувствительности — `docs/reviews/test-sensitivity.md`. |
| T07 | `.github/workflows/release-please.yml` (`googleapis/release-please-action@v5.0.4`, режим manifest), `release-please-config.json`, `.release-please-manifest.json` (0.1.0), `version` в корневом package.json. Формат Conventional Commits со ссылкой на тикет записан в AGENTS.md. На день отчёта workflow ещё не запускался; после публикации открыт PR #20. |
| T08 | Один процесс: Fastify раздаёт собранный UI (`@fastify/static` 11.0.0) с SPA-fallback, а `/api/*` 404 остаётся JSON. Добавлены Dockerfile (multi-stage, `USER node`, `HOST=0.0.0.0`, `PORT`) и `.dockerignore`. README: команды, контейнер, данные в памяти, одна реплика, нет авторизации, открытые данные гостей, `APP_NOW` только для тестов. |

## Расширения контракта (внесены в docs/specification.md)

- `GET /api/booking-window` → `{timeZone, firstDate, lastDate}`. Нужен, чтобы окно в UI считалось по часам сервера, а не браузера. Без него e2e с замороженными часами разошёлся бы с UI.
- `Booking.eventTypeTitle` — по решению 05.
- `INTERNAL_ERROR` (500) объявлен в каждой операции TypeSpec. Тест `apps/api/test/errors.test.ts` проверяет ответ по OpenAPI и что подробности ошибки не утекают.
- id типа: `maxLength 64`. Решение 04 говорит только «безопасный slug», так что предел — моё дополнение. **Нужно подтверждение или отказ.**

## Решения на подтверждение пользователя

1. **Проверка типов SDK — решено пользователем 2026-12-23 (вариант «отдельный TS-проект»).** Совместимой версии или настройки Hey API нет: 0.99.0 — последняя, без `@ts-nocheck` её рантайм даёт 12 ошибок `exactOptionalPropertyTypes`, `bundle: false` подключает deprecated `@hey-api/client-fetch` 0.13.1, а 0.90.10 даёт 15 ошибок. Сделано:
   - `@ts-nocheck` убран из генератора (`packages/contract/openapi-ts.config.ts`); в `apps/web/src/api/generated` его нет (0 файлов). Генерируемые файлы руками не правились, только `npm run generate`;
   - `apps/web/tsconfig.sdk.json` — отдельный проект (`composite`, `emitDeclarationOnly`, вывод в `apps/web/.tsbuild/sdk`, каталог в `.gitignore`, `.dockerignore`, oxlint, oxfmt и Knip). Все строгие настройки `tsconfig.base.json`, кроме `exactOptionalPropertyTypes: false`;
   - `apps/web/tsconfig.json` и `tsconfig.test.json` исключают `src/api/generated` и ссылаются на проект SDK через `references`. Строгие настройки прежние. `tsc --listFiles`: 0 исходников SDK, только `.tsbuild/sdk/*.d.ts`. Пробный файл с неверным `Booking` дал ошибку типов, то есть код приложения по-прежнему проверяется против типов SDK. Файл удалён;
   - `npm run typecheck -w @call-calendar/web` = `tsc -b tsconfig.sdk.json && tsc -p tsconfig.json --noEmit && tsc -p tsconfig.test.json --noEmit`. Входит в корневой `typecheck`, а значит в `check` и CI (`check.yml`, комментарий у шага);
   - ограничение записано в ADR 0001 и AGENTS.md.

2. **Knip `ignoreDependencies` для `@typespec/http`, `@typespec/openapi`, `@typespec/openapi3`.** Knip не разбирает импорты из `.tsp`, поэтому это ложное срабатывание.
3. **Ajv `strict: false` в `apps/api/test/support/openapi.ts`.** Strict-режим Ajv отвергает служебные ключевые слова OpenAPI. На проверку структуры ответов это не влияет.
4. Генерируемые пути исключены из oxfmt, oxlint и Knip. Причина записана в `.oxlintrc.json`. Ослаблением я это не считаю: эти файлы не правятся вручную.

## Проверки (локально, macOS arm64, Node 22.19.0, npm 11.18.0)

| Команда | Exit | Результат |
| --- | --- | --- |
| `PLAYWRIGHT_CHANNEL=chrome npm run check` | 0 | generate:check «up to date»; format, lint (`--deny-warnings`), typecheck (web + test + e2e), knip чистые; API **97 passed**, web **25 passed**, Playwright **5 passed**; `git diff --check` exit 0 |
| `npm run build` | 0 | входит в webServer Playwright |
| эксперимент чувствительности | 1 → 0 | см. `docs/reviews/test-sensitivity.md` |
| `npm audit --omit=dev` | 0 | 0 уязвимостей в зависимостях рантайма |
| `npm audit` | 1 | 6 (2 critical, 3 high, 1 moderate) в транзитивных `cross-spawn`, `js-yaml`, `semver` у `@hey-api/openapi-ts`; исправление — откат на 0.90.10, это breaking. Оставлено: dev-инструмент, читает только наш контракт, в образ не попадает. **Решение за человеком.** |

Playwright шёл через установленный Google Chrome 159 (`PLAYWRIGHT_CHANNEL=chrome`). Chromium 1260 для Playwright 1.66.1 локально не скачивался. CI ставит его командой `npx playwright install --with-deps chromium`.

Вручную в браузере (dev-серверы): каталог, форма владельца, календарь и выбор слота при 375×812 и на десктопе. Найдены и исправлены «2027 г..» (двойная точка) и «с четверг» (неверный падеж) в строке окна записи.

### Docker / контейнер

Итоговая проверка — Docker Desktop (Engine 29.8.1), который пользователь включил по ходу шага. Dockerfile из репозитория без изменений:

- `docker pull node:22.19.0-bookworm-slim` → exit 0.
- `docker build -t call-calendar:step6 .` → exit 0. Размер образа 453 МБ. Внутри Node v22.19.0, npm 11.18.0, процесс работает от `node`.
- `docker run -p 18090:3000`:
  - `/api/health` 200 JSON; `/api/booking-window` 200;
  - `/book` и `/owner/bookings` 200 text/html (SPA);
  - `/api/nope` 404 JSON `NOT_FOUND`;
  - `POST /api/event-types` 201, `POST /api/bookings` 201 (синтетический гость); `GET /api/bookings` показывает встречу.
- После `docker restart` список типов пустой: сброс данных подтверждён.
- `-e PORT=8080 -p 18091:8080` → `/api/health` 200.
- Контейнеры удалены, образ `call-calendar:step6` остался локально.

Раньше, пока Docker Desktop был выключен, сборка через Podman 5.7.1 не прошла: базовый слой не скачивался ни с Docker Hub, ни с зеркала public.ecr.aws. Проверочная сборка в изолированной копии на `node:22-bookworm` дала те же HTTP-результаты. Теперь она перекрыта проверкой выше.

## Ревью интеграционного результата

Два независимых ревью только на чтение: стандарты AGENTS.md и соответствие ТЗ/тикетам.

Исправлено по итогам:
- длина `title`, `description`, `guestName` проверялась до обрезки пробелов, хотя спецификация требует «после trim». Теперь `parseInput` обрезает перечисленные поля до проверки схемой; добавлены тесты 120 символов + пробелы. `guestEmail` тоже обрезается;
- 500 не был объявлен в контракте → объявлен, добавлен тест;
- дата в UI бралась `startAt.slice(0, 10)` → `formatMeeting` форматирует дату и время через Intl в поясе сервера; добавлен тест с UTC-моментом. Заодно убрано дублирование в трёх местах;
- API-тест «17:30 + 30 минут = конец ровно в 18:00 → 201»;
- в vitest web подключены `*.test.ts`.

Принято к сведению, не исправлялось (оценочные замечания, на ревью Codex):
- дублирование в API: поиск типа с 404 в двух маршрутах, проверка окна в `startProblem` повторяет `isInWindow`;
- ограничения контракта продублированы литералами в формах UI (120, 254, 2000, 15–480, шаблон id). Это клиентская валидация для UX, сервер остаётся источником правды;
- `OwnerBookingsPage` запрашивает `/booking-window` только ради `timeZone`;
- любой 4xx от Fastify без своего кода (413, 415) отдаётся как 400 `VALIDATION_ERROR`;
- состояния ошибки и повтора отдельно протестированы только в каталоге; на всех страницах используется общий `QueryStatus`;
- Playwright запускается только в профиле Desktop Chrome. Узкий экран проверен вручную (см. выше) и jsdom-тестом мобильного меню;
- правило «прошедшие старты не принимаются» через API неотличимо от проверки окна, потому что окно начинается завтра. Защищено модульным тестом.

## Исправления по ревью Codex (повторное ревью шага 6)

1. **Тест гонки зависел от порядка запросов.** В «lets exactly one of many concurrent conflicting requests succeed» были интервалы 09:30–10:30 и 10:30–11:00, которые не пересекаются. Теперь все шесть запросов попарно пересекаются (каждый покрывает 10:00–10:30): 60 мин с 10:00 и 09:30 и 30 мин с 10:00. Ровно один успех не зависит от порядка. Три повторных прогона — зелёные.
2. **`/api?x=1` попадал в SPA.** `apps/api/src/app.ts` теперь решает по пути без query string. Регрессионный тест в `apps/api/test/static.test.ts` проверяет `/api`, `/api?x=1`, `/api/unknown`, `/api/unknown?date=…`: 404 JSON `NOT_FOUND`. Со старой проверкой тест падает на `/api?x=1`, с новой проходит.
3. **`@ts-nocheck`** — заменён отдельным TS-проектом SDK по решению пользователя (см. «Решения на подтверждение пользователя», п. 1).

### Проверка из чистого состояния (после замены `@ts-nocheck`)

Удалены `node_modules` (корень и workspaces), три генерируемых каталога, `apps/*/dist`, `apps/web/.tsbuild`, `*.tsbuildinfo`, `test-results`.

| Команда | Exit | Результат |
| --- | --- | --- |
| `npm ci` | 0 | |
| `npm run generate` | 0 | 21 файл, без `@ts-nocheck` |
| `PLAYWRIGHT_CHANNEL=chrome npm run check` | 0 | «Generated artifacts are up to date (21 files)»; typecheck начинается с `tsc -b tsconfig.sdk.json`; API 97, web 25, Playwright 5 passed |
| `npm run build` | 0 | `apps/api/dist/server.js`, `apps/web/dist/index.html` |
| `git diff --check` | 0 | |

Docker после этой правки повторно не собирался: Dockerfile вызывает только `npm run build` (vite), проверка типов в образ не входит.

## Недоступные или непроверенные внешние проверки

На момент отчёта 2026-12-23:

- **GitHub Actions CI** (`check.yml`, `hexlet-check.yml`) не запускался: push ещё не был разрешён. Результата CI не было.
- **Drift-проверка в CI** ещё не выполнялась: генерируемые файлы не были закоммичены.
- **release-please** не запускался, release-PR не был проверен.
- **GitHub Issues и метки** не были созданы. Тикеты лежали только в `docs/tickets/`.
- **Облачный деплой** ещё не начинался: это шаг 7.
- TestIT не использовался.

## После публикации

2026-12-24 пользователь опубликовал `main`. История реализации — `ba169ed` (`feat: add call calendar booking service`, Refs #11–#18). Текущий `main` после документов — см. docs/reviews/step-7.md.

- `check`, `hexlet-check` и `release-please` на `main` завершились успешно, в том числе на `5540650`: [check](https://github.com/vasiliy112112/ai-for-developers-project-386/actions/runs/51451631957), [hexlet-check](https://github.com/vasiliy112112/ai-for-developers-project-386/actions/runs/51451631868), [release-please](https://github.com/vasiliy112112/ai-for-developers-project-386/actions/runs/51451631816).
- Генерируемые файлы входят в `ba169ed`, drift-проверка в CI проходит внутри `npm run check`.
- release-please открыл PR [#20](https://github.com/vasiliy112112/ai-for-developers-project-386/pull/20) `chore(main): release call-calendar 0.2.0`. PR не смёржен.
- Issues #1–#19 и метки созданы. Карта — #1, решения #2–#9 закрыты с ответами, спецификация — #10, тикеты T01–T09 — #11–#19.
- Публичный сервис и повторный сценарий записаны в docs/reviews/step-7.md.

## Изменённые и новые файлы (основное)

- Контракт и генерация: `packages/contract/**`, `scripts/check-generated.mjs`, три генерируемых каталога.
- API: `apps/api/src/{app,server,errors,validation,store}.ts`, `src/domain/schedule.ts`, `src/routes/*`, `apps/api/test/**`.
- UI: `apps/web/src/{api,components,pages}/**`, `format.ts`, `AppRoutes.tsx`, `apps/web/test/**`, `tsconfig.test.json`, `vite.config.ts`; удалён `PlaceholderPage.tsx`.
- e2e и проверки: `e2e/booking.spec.ts`, `playwright.config.ts`, `tsconfig.e2e.json`, корневой `package.json`/`package-lock.json`, `knip.json`, `.oxlintrc.json`, `.oxfmtrc.json`, `.gitignore`, `.github/workflows/check.yml` (установка Chromium).
- Релиз и контейнер: `.github/workflows/release-please.yml`, `release-please-config.json`, `.release-please-manifest.json`, `Dockerfile`, `.dockerignore`.
- Документы: `AGENTS.md`, `README.md`, `docs/specification.md`, `docs/adr/0001-proposed-implementation.md`, `docs/tickets/T01–T08`, `docs/reviews/test-sensitivity.md`, этот отчёт.
- Не тронуты: `.github/workflows/hexlet-check.yml`, `.github/workflows/README.md`, имя репозитория.
