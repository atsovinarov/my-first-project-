# AI-Секретарь

Многоагентная система в Claude Code: координатор + 4 субагента (Юрист, Финансовый, Ресёрч, Ассистент) для рутинных операций — документы, учёт денег, ресёрч, расписание и проекты.

## Что внутри

- `CLAUDE.md` — координатор: маршрутизация запросов и pipeline-оркестрация.
- `.claude/agents/` — четыре субагента:
  - `lawyer.md` — Юрист (DE / AM / US), анализ и создание документов.
  - `financial.md` — Финансовый, ведёт `Финансы.xlsx` в Google Sheets.
  - `research.md` — Ресёрч (FireCrawl) → отчёты в Google Docs.
  - `assistant.md` — Personal PM (Google Calendar + Todoist), включая декомпозицию проектов.
- `.claude/settings.json` — публичные MCP-конфиги.
- `.claude/settings.local.json` — API-ключи MCP (**gitignored**).
- `docs/superpowers/specs/` — спецификации.
- `docs/superpowers/plans/` — планы реализации.

## Требуется

- Claude Code (последняя версия).
- Google-аккаунт.
- Аккаунты: [Todoist](https://todoist.com/), [FireCrawl](https://firecrawl.dev/), Google-аккаунт с доступом к Drive / Docs / Sheets / Calendar (через run.tools hosted MCPs или Google Cloud Console).
- Опционально: Claude Code skills `pdf` и `docx` (через `/plugin`).

## Установка

1. **Клонировать** репозиторий в локальную папку, открыть её в Claude Code.
2. **Создать `.mcp.json`** в корне проекта по шаблону (этот файл gitignored):

   ```json
   {
     "mcpServers": {
       "todoist": {
         "type": "http",
         "url": "https://ai.todoist.net/mcp"
       },
       "firecrawl": {
         "command": "npx",
         "args": ["-y", "firecrawl-mcp"],
         "env": { "FIRECRAWL_API_KEY": "fc-..." }
       },
       "googledocs":     { "type": "http", "url": "https://googledocs.run.tools" },
       "googlesheets":   { "type": "http", "url": "https://googlesheets.run.tools" },
       "googledrive":    { "type": "http", "url": "https://googledrive.run.tools" },
       "googlecalendar": { "type": "http", "url": "https://googlecalendar.run.tools" }
     }
   }
   ```

   Подставить свой FireCrawl-ключ. Google-сервисы через run.tools — публичные hosted MCP, OAuth-авторизация в браузере при первом запросе. Если хотите self-hosted Google MCP с собственным Cloud Console — см. `docs/superpowers/specs/2026-05-16-ai-secretary-design.md`, раздел «Приложение А».

3. **Установить skills:** в Claude Code `/plugin` → `pdf`, `docx` (если планируется генерация PDF/Word).
4. **Перезапустить Claude Code.**
5. **Проверить MCP:** в чате `/mcp` — должны быть `connected` 6 серверов (`todoist`, `firecrawl`, `googledocs`, `googlesheets`, `googledrive`, `googlecalendar`).
6. **При первом обращении к Google-сервисам** — пройти OAuth в браузере.

## Использование

Просто пишите запросы на естественном языке. Координатор сам выберет агента.

### Примеры

- `«Проверь этот договор» + файл.pdf` → Юрист анализирует → отчёт.
- `«Я потратил 50€ на такси»` → Финансовый → запись в `Финансы.xlsx`.
- `«Найди обзоры наушников Sony WH-1000XM6»` → Ресёрч → отчёт в Google Docs.
- `«Поставь встречу завтра в 15:00»` → Ассистент → событие в календаре.
- `«Сделай договор аренды для Берлина с учётом немецкого права»` → pipeline Research (FireCrawl поиск + скрейп) → Lawyer.

### Pipeline-сценарии

Когда запрос задействует несколько доменов, координатор покажет план: `«Сделаю: Research → Lawyer. ОК?»`. После подтверждения — выполнит цепочку, передавая результаты.

## Структура Google Drive

При первом запуске Финансовый/Ресёрч/Юрист создают папку `AI-Secretary/` в корне Drive:

```
AI-Secretary/
├── Legal/{Contracts, Acts, Reports}/
├── Finance/Финансы.xlsx
├── Research/
└── Meetings/   (на будущее)
```

## Troubleshooting

- **MCP `failed` в `/mcp`** — проверить API-ключ в `.mcp.json`, перезапустить Claude Code.
- **Google-сервис 403** — пройти OAuth в браузере (`/mcp` → кнопка `Needs Auth` рядом с нужным сервером).
- **Project MCPs не подгружаются вообще** — Claude Code в VSCode читает MCP только из `.mcp.json` в корне проекта; `.claude/settings.json` для этого не используется.
- **Юрист сохраняет в Google Doc вместо PDF** — skills `pdf`/`docx` не установлены. Установить через `/plugin` или экспортировать из Google Docs (File → Download).
- **Координатор не показывает план перед pipeline** — пересмотреть формулировку в `CLAUDE.md`, раздел «Pipeline-протокол», пункт 1.

## Дальнейшее развитие

Out of scope текущего релиза: Email-агент (Gmail), транскрипция встреч, голосовой ввод, многопользовательский режим, веб-интерфейс. См. раздел 9 спецификации.