# Changelog

Все изменения в каталоге MCP-серверов для 1С.

## [2026-11-29]

### Добавлено

- `1c-odata-mcp` — MCP-сервер для данных учёта через штатный OData: Бухгалтерия 3.0 и УТ 11, по умолчанию только чтение. По issue [Untru/1c-mcp#9](https://github.com/Untru/1c-mcp/issues/9)

## [2026-09-28] (2)

### Добавлено

- `gyrfalcon` — MCP-сервер на Rust: детерминированный индекс кода и метаданных, граф вызовов с оценкой достоверности, перехваты расширений, мультипроектность. Добавлен по issue [Untru/1c-mcp#7](https://github.com/Untru/1c-mcp/issues/7)

## [2026-09-28]

### Изменено

- README переписан: вместо карточек-таблиц и дублирующих матриц — короткие человеческие описания «что это и зачем» (1100 → ~520 строк). Убраны матрицы совместимости, архитектурные паттерны и сводная таблица: стек, транспорт и требования теперь в одной строке под каждым проектом
- Наверху README — **топ-15 по звёздам**, который пересобирается автоматически каждый понедельник (`scripts/update_top.py` + workflow `update-top.yml`)
- Новый шаблон записи в CONTRIBUTING.md
- `1c-rest-mcp` переименован автором в `aprovodka` (34 инструмента поверх OData)
- Обновлены описания EDT-MCP (импорт/выгрузка `.cf`/`.cfe`, v2.18) и 1C: Platform Tools MCP (запросы через OData, v0.3)
- Помечены проекты без обновлений 9+ месяцев: bsl-graph, compose4mcp, 1C_MCP_metadata, bsl-mcp, mcp-1c-v1, 1c-accounting-mcp

### Добавлено

- Новый раздел **UI-тестирование и агент в интерфейсе**: `1C Testpilot` (ROCTUP) — MCP к клиенту тестирования 1С без Vanessa; `qa-mcp` — Gherkin-сценарии на протоколе TestManager/TestClient
- Skills: `cc-1c-skills` (самый звёздный 1С-AI-репозиторий на GitHub), `1c-ai-dev-env`, `xbsl-ai-skills` (1С:Элемент 10.0)
- EDT: `edt-bridge`, `AI-EDT`, `1C_EDT_MCP_PUBLIC`; редактор `BslEdit`
- Код и метаданные: `code-index-mcp`, `bsl-atlas`
- Справка: `bsl-context`, `mcp-bsl-platform-help-context`
- Проверка кода: `1c-lsp-mcp-skill`, бенчмарк LLM для BSL `PRISM`
- Живая база: `onec-client-mcp-devkit`; данные: `mcp-rsv-data`, `INFATON MCP35`
- Коммерческие: `Pilot 1C` (Инфостарт), `My1cMCP`

## [2026-08-25] (3)

### Добавлено

- `one-s-mcp` — коммерческая платформа MCP-серверов для 1С: локальный семантический поиск по коду и метаданным, граф вызовов, анализ влияния изменений с учётом расширений, справка платформы и БСП, проверка кода по стандартам разработки. Индексация и поиск выполняются на машине разработчика. Добавлена запись в раздел «Коммерческие продукты», строка в сводную таблицу и в матрицу совместимости по транспорту (stdio)

## [2026-08-25] (2)

### Добавлено

- `ИИкона (1c-ai-connector)` — расширение-платформа для интеграции LLM в 1С:Предприятие: агентская петля (function calling), RAG, MCP-сервер, мониторинг ошибок с ИИ-диагнозом, генератор диаграмм. Добавлено по issue [Untru/1c-mcp#4](https://github.com/Untru/1c-mcp/issues/4)

## [2026-08-25]

### Добавлено

- Новый раздел **1C:Element** — неофициальные MCP-инструменты для новой облачной платформы 1С (1cmycloud.com): `elemctl` (CLI + MCP-сервер для Console API v2) и `xbsl` (линтер, LSP и MCP-сервер для XBSL-кода)
- `claude-code-skills-1c` и `cursor-1c-skills` (Desko77) — 116-117 skills и 40 правил для сборки/разбора исходников 1С из XML через Claude Code и Cursor
- `1c-ai-mcp` (Desko77) — MCP-сервер для 1С:Напарник с 12 инструментами и режимом Direct
- Краткая справка о новостях экосистемы MCP и Agent Skills в шапке README (спецификация MCP `2026-07-28`, Agent Skills как открытый стандарт agentskills.io)

### Изменено

- `cursor_rules_1c` переименован в `ai_rules_1c`: проект вырос из Cursor-only набора правил в кросс-платформенный тулкит для 11+ AI-инструментов (13 субагентов, 8+ SKILL-пакетов, ~25 файлов правил)
- Обновлено описание `1c-mcp-metacode`: релизы v2.0.0 и v2.0.1 — встроенный AI-агент, семантический поиск по BSL, поддержка расширений, загрузка из XML-выгрузки, веб-консоль
- Добавлены строки в матрицу совместимости по транспорту (`elemctl`, `1c-ai-mcp`) и в сводную таблицу проектов

## [2026-07-29]

### Добавлено

- Добавлены rlm-tools-bsl, bsl-analyzer и v8-runner.

### Изменено

- Обновлено описание Unica: отражена поддержка Codex и Claude Code, уточнена поддерживаемая платформа 1С 8.3.27.x.

## [2026-05-07]

### Изменено

- Масштабное обновление каталога: новые категории (Графовый анализ, Наборы правил и скиллов), 10+ новых серверов
- Добавлены: bsl-graph, 1c-log-checker, 1c-ai-sandbox, v8-session-manager, Unica, cursor_rules_1c, 1C: Platform Tools MCP/Skills, 1C_MCP_metadata, 1c-templates-mcp, OneRPA Suite
- Добавлены разделы: Сценарии использования, Архитектурные паттерны, Матрица совместимости
- Добавлены статусы проектов (Active / Beta / Experimental / Archived)
- Добавлен CONTRIBUTING.md с шаблоном записи
- Добавлены GitHub Issue/PR шаблоны
- Добавлен CI: проверка ссылок (Lychee) + markdown lint

## [2026-03-22]

### Добавлено

- Секция Star History с графиком

## [2026-03-17]

### Изменено

- Обновлены описания серверов

## [2026-02-28]

### Добавлено

- Бейджи GitHub Stars в сводной таблице
- Разделение таблицы на Open Source и Коммерческие

## [2026-02-27]

### Добавлено

- Первоначальный каталог: EDT-MCP, 1c_mcp, 1c-mcp-toolkit, http1c, mcp-1c, 1c-mcp-metacode, mcp-1c-v1, mcp-bsl-platform-context, 1c-syntax-helper-mcp, mcp-onec-test-runner, mcp-bsl-lsp-bridge, 1c-rest-mcp, compose4mcp, ARQA MCP Server, 1c-accounting-mcp
- Коммерческие: OneMCP, VibeCoding1C, Infostart MCP
- onec-help-mcp, bsl-mcp, 1c-buddy, spring-mcp-1c-copilot
- CodePilot1C, 1C: Platform Tools MCP
