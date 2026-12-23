# Трекер задач

Целевой репозиторий из Hexlet и README: https://github.com/vasiliy112112/ai-for-developers-project-386.
Курс требует GitHub Issues. Трекер опубликован: https://github.com/vasiliy112112/ai-for-developers-project-386/issues

- Карта решений: #1
- Решения 01–08: #2–#9, закрыты с записанными ответами
- Спецификация: #10
- Тикеты T01–T09: #11–#19, зависимости указаны в каждом Issue

Локальные копии остаются в `docs/decision-map.md`, `docs/specification.md`, `docs/decisions/` и `docs/tickets/`. Ссылки T01–T09 — локальные идентификаторы; соответствующие номера Issues: T01=#11 … T09=#19.
PRs as a request surface: no.

## Локальные соглашения

Описывают фактический формат docs/tickets/*.md; локальные файлы дублируют опубликованные Issues.

- Спецификация: docs/specification.md и #10. Тикет: docs/tickets/TNN-<slug>.md, один файл на тикет, номера с 01.
- Первая строка после заголовка: `Спецификация: ../specification.md. Зависимости: TNN, TNN | нет. Статус: <статус>.`
- Статусы: `не начат`, `в работе`, `готов к ревью`, `принят`. Принятие ставит только пользователь после ревью Codex. Роль триажа, если нужна, — отдельная строка `Метка: <метка>` из triage-labels.md.
- Тикет разблокирован, когда все тикеты из «Зависимости» имеют статус `принят`.
- Строка `Ждёт решений: NN, NN` ссылается на тикеты-решения docs/decisions/ и Issues #2–#9.
- `**Что делаем:**` — поведение глазами пользователя (по шаблону /to-tickets).
- Комментарии и история — в конце файла под `## Комментарии`.

## Wayfinding operations

- Карта: GitHub Issue #1 и docs/decision-map.md.
- Дочерний тикет-решение: docs/decisions/NN-<slug>.md и Issues #2–#9; строки `Тип: research | prototype | grilling | task` и `Статус: открыт | взят | решён`.
- Блокировка: строка `Заблокирован: NN, NN`.
- Frontier пуст: решения 01–08 решены и закрыты в Issues.
- Метки wayfinder:map и wayfinder:grilling созданы в GitHub.
