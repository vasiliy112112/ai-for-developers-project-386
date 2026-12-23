# Шаг 3 — Агентная среда

Статус: готов к ревью Codex. Не принят. Проверка в настоящей новой сессии Claude ещё не выполнена (см. ниже).

## Что сделано

- Проверено наличие обязательных скиллов и их локальных зависимостей в `.claude/skills`. Установка не повторялась, setup-matt-pocock-skills не запускался, в GitHub ничего не записывалось.
- Проверены docs/agents/*.md, GLOSSARY.md, docs/adr/ и блок `## Agent skills`.
- Найдены и закрыты три пробела в локальной конфигурации (подробности ниже). Ещё исправлен мой дефект шага 2 в AGENTS.md.
- Конфигурация прочитана так, как её получает новая сессия: CLAUDE.md → `@AGENTS.md` → docs/agents/*.md.

## Скиллы

Источник: mattpocock/skills, commit `9ea1c1c10c8cb59cb34d2f9f3c9f20199c144280`. В `.claude/skills` 39 каталогов; skills-lock.json содержит записи с тем же commit.

| Скилл | SKILL.md | Как вызывается | Локальные зависимости | Итог |
| --- | --- | --- | --- | --- |
| setup-matt-pocock-skills | есть | только пользователем | domain.md, issue-tracker-{github,gitlab,local}.md, triage-labels.md — все на месте | есть |
| grill-with-docs | есть | только пользователем | grilling, domain-modeling | есть |
| implement | есть | только пользователем | tdd, code-review | есть |
| wayfinder | есть | только пользователем | research, grilling, prototype, domain-modeling, triage; раздел «Wayfinding operations» в документе трекера | есть (раздел добавлен) |
| to-spec | есть | только пользователем | triage, prototype; шаблон спецификации внутри SKILL.md | есть |
| to-tickets | есть | только пользователем | triage, prototype; шаблоны тикетов внутри SKILL.md | есть |
| implement-spec | есть | только пользователем | implement, tdd, research, code-review, to-spec, to-tickets | есть |
| tdd | есть | модель и пользователь | mocking.md, tests.md | есть |
| code-review | есть | модель и пользователь | документ трекера (ссылки на Issues в коммитах) | есть |

«Только пользователем» означает `disable-model-invocation: true` во frontmatter. Такие скиллы запускаются slash-командой (`/grill-with-docs` и т. д.), а в список скиллов, доступных модели, не попадают. Это совпадает с тем, что видно в текущей сессии: в списке модели есть tdd, code-review, grilling, domain-modeling, research, prototype, а семи скиллов с этим флагом нет. Сами slash-команды в интерфейсе я не вызывал.

Каждый скилл, если трекер не предоставлен, просит запустить `/setup-matt-pocock-skills`. Здесь трекер задан блоком `## Agent skills` и docs/agents/*.md, поэтому setup не нужен.

## docs/agents и домен

| Требование | Итог | Где |
| --- | --- | --- |
| Целевой трекер GitHub Issues указан | да | issue-tracker.md: репозиторий vasiliy112112/ai-for-developers-project-386, «Курс требует GitHub Issues» |
| Локальный режим явный | да | «Пользователь явно выбрал подготовку локально без публикации»; пути карты, спецификации и тикетов |
| Запрет публикации явный | да | «Публиковать, закрывать Issues, назначать исполнителей и создавать метки нельзя» |
| Метки стандартные | да | triage-labels.md: needs-triage, needs-info, ready-for-agent, ready-for-human, wontfix |
| GLOSSARY.md | найден | корень репозитория |
| docs/adr/ | найден | 0001-proposed-implementation.md |
| Схема домена | single-context | domain.md |

## Найденные пробелы и исправления

1. **Нет раздела «Wayfinding operations».** /wayfinder берёт из документа трекера, где живут карта, дочерние тикеты, блокировки и frontier. Без раздела он перешёл бы на шаблон `.scratch/` в обход наших путей. Добавлен раздел: карта — docs/decision-map.md, тикеты-решения — docs/decisions/NN-<slug>.md, строки `Тип`, `Статус`, `Заблокирован`, правила взятия и решения.
2. **Не были описаны локальные операции трекера** («опубликовать», «получить тикет», «закрыть работу», статусы, разблокировка). Добавлен раздел «Локальные соглашения». Он описывает фактический формат docs/tickets/*.md (строка «Спецификация… Зависимости… Статус…») и запрещает закрывать внешние Issues. Статус `принят` ставит только пользователь после ревью Codex.
3. **В triage-labels.md не было таблицы соответствия ролей.** Скиллы ищут соответствие роли и метки. Добавлена таблица по шаблону, строки меток совпадают с ролями.
4. **Блок `## Agent skills`** приведён к структуре шаблона (`### Issue tracker`, `### Triage labels`, `### Domain docs`), содержание сохранено. Блок остаётся в AGENTS.md, хотя шаблон предлагает CLAUDE.md. CLAUDE.md импортирует AGENTS.md через `@AGENTS.md`, поэтому блок попадает в контекст, а правило проекта «AGENTS.md — общий файл» соблюдено.
5. **Мой дефект шага 2:** при вставке разделов «Окружение и команды» и «Структура» два общих правила («Не ослабляй тесты…» и «Секреты… TestIT…») оказались под «Структурой». Возвращены в «Правила проекта», текст не изменён.

Существующие тикеты T01–T08, спецификация и карта не менялись.

## Конфигурация глазами новой сессии

Цепочка загрузки: CLAUDE.md (заголовок `/init`, `@AGENTS.md`, указание начать с docs/claude-code-prompt.md) → AGENTS.md → docs/agents/*.md по ссылкам.

- **Трекер:** целевой — GitHub Issues в vasiliy112112/ai-for-developers-project-386. Фактически — локальный markdown: docs/specification.md, docs/tickets/TNN-*.md, docs/decision-map.md, docs/decisions/ для wayfinder. Публикация запрещена, метки в GitHub не созданы.
- **Реальные команды проверки:** `npm run check` (oxfmt → oxlint → tsc → knip → vitest), `npm run build`, один тест — `npm run test -w @call-calendar/api -- test/health.test.ts -t "responds 200"`. Окружение: Node 22.19.0, npm 11.18.0.
- **Пути документов:** GLOSSARY.md, docs/adr/, docs/agents/{issue-tracker,triage-labels,domain}.md, docs/specification.md, docs/decision-map.md, docs/tickets/, docs/reviews/step-N.md, docs/claude-code-prompt.md, docs/preparation.md.

Это моё чтение файлов в текущей сессии, у которой уже есть контекст шагов 1–2. Оно не заменяет проверку новой сессией.

## Проверка в настоящей новой сессии — требуется

Подменить её этой сессией нельзя. Нужно открыть новую сессию Claude Code в корне проекта и отправить:

```text
Ничего не меняй и не запускай установку. По конфигурации проекта ответь: 1) какой трекер задач и где сейчас лежат спецификация, тикеты и карта; 2) какие реальные команды проверки, сборки и запуска одного теста; 3) где словарь, ADR и docs/agents; 4) доступны ли /grill-with-docs, /implement, /wayfinder, /to-spec, /to-tickets, /implement-spec, /tdd, /code-review, /setup-matt-pocock-skills.
```

Ожидаемый ответ совпадает с разделом выше. Наличие slash-команд стоит проверить по меню `/` в той сессии.

## Команды

| Команда | Exit code | Что проверено |
| --- | --- | --- |
| `git branch --show-current`, `git status --short` | 0 | ветка main, изменения только в рабочем дереве |
| `ls .claude/skills`, frontmatter и ссылки в SKILL.md девяти скиллов | 0 | наличие, способ вызова, зависимости |
| проверка `test -f <dep>/SKILL.md` для grilling, domain-modeling, tdd, code-review, research, prototype, triage, implement, to-spec, to-tickets, setup-matt-pocock-skills | 0 | все зависимости на месте |
| `npm run check` | 0 | правки документов не сломали проверки (md и docs исключены из oxfmt) |
| `git diff --check` | 0 | нет ошибок пробелов в отслеживаемых файлах |

Тесты приложения на этом шаге не менялись; шаг документальный.

## Изменённые файлы

- docs/agents/issue-tracker.md — разделы «Локальные соглашения» и «Wayfinding operations».
- docs/agents/triage-labels.md — таблица ролей и меток.
- AGENTS.md — структура блока `## Agent skills`; два правила возвращены в «Правила проекта».
- docs/reviews/step-3.md — этот отчёт (новый).

## Ограничения

На момент этого отчёта:

- Проверка в новой сессии Claude не выполнена: нужна пользователю (промпт выше).
- Требование курса о доступном GitHub-трекере ещё не выполнено: нет авторизации gh и разрешения на публикацию. Локальные файлы его не заменяют.
- Метки в GitHub не созданы, Issues нет.
- Коммитов и push нет. CI не запускался.

Позднее, 2026-12-24, трекер опубликован: Issues #1–#19 и метки из docs/agents/triage-labels.md. См. docs/agents/issue-tracker.md и docs/reviews/step-7.md. Текст выше описывает день шага 3, не текущий репозиторий.
