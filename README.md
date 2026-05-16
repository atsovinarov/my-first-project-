# AI-Секретарь

Многоагентная система в Claude Code: координатор + 4 субагента (Юрист, Финансовый, Ресёрч, Ассистент) для рутинных операций — документы, учёт денег, ресёрч, расписание и проекты.

## Что внутри

- `CLAUDE.md` — координатор: маршрутизация запросов и pipeline-оркестрация.
- `.claude/agents/` — четыре субагента:
  - `lawyer.md` — Юрист (DE / AM / US), анализ и создание документов.
  - `financial.md` — Финансовый, ведёт `Финансы.xlsx` в Google Sheets.
  - `research.md` — Ресёрч (Brave Search + FireCrawl) → отчёты в Google Docs.
  - `assistant.md` — Personal PM (Google Calendar + Todoist), включая декомпозицию проектов.
- `.claude/settings.json` — публичные MCP-конфиги.
- `.claude/settings.local.json` — API-ключи MCP (**gitignored**).
- `docs/superpowers/specs/` — спецификации.
- `docs/superpowers/plans/` — планы реализации.

## Требуется

- Claude Code (последняя версия).
- Google-аккаунт.
- Аккаунты: [Todoist](https://todoist.com/), [FireCrawl](https://firecrawl.dev/), [Brave Search API](https://api.search.brave.com/), Google Cloud Console.
- Опционально: Claude Code skills `pdf` и `docx` (через `/plugin`).

## Установка

1. **Клонировать** репозиторий в локальную папку, открыть её в Claude Code.
2. **Создать `.claude/settings.local.json`** по шаблону:

   ```json
   {
     "mcpServers": {
       "firecrawl": {
         "command": "npx",
         "args": ["-y", "firecrawl-mcp"],
         "env": { "FIRECRAWL_API_KEY": "fc-..." }
       },
       "brave-search": {
         "command": "npx",
         "args": ["-y", "@modelcontextprotocol/server-brave-search"],
         "env": { "BRAVE_API_KEY": "BSA-..." }
       },
       "google-workspace": {
         "command": "npx",
         "args": ["-y", "@taylorwilsdon/google-workspace-mcp"],
         "env": {
           "GOOGLE_CLIENT_ID": "...apps.googleusercontent.com",
           "GOOGLE_CLIENT_SECRET": "GOCSPX-..."
         }
       }
     }
   }
   ```

   Подставить свои ключи. Подробная инструкция по получению — `docs/superpowers/specs/2026-05-16-ai-secretary-design.md`, раздел «Приложение А».

3. **Установить skills:** в Claude Code `/plugin` → `pdf`, `docx` (если планируется генерация PDF/Word).
4. **Перезапустить Claude Code.**
5. **Проверить MCP:** в чате `/mcp` — должны быть `connected` все 4 сервера (`todoist`, `firecrawl`, `brave-search`, `google-workspace`).
6. **При первом обращении к Google Workspace** — пройти OAuth в браузере.

## Использование

Просто пишите запросы на естественном языке. Координатор сам выберет агента.

### Примеры

- `«Проверь этот договор» + файл.pdf` → Юрист анализирует → отчёт.
- `«Я потратил 50€ на такси»` → Финансовый → запись в `Финансы.xlsx`.
- `«Найди обзоры наушников Sony WH-1000XM6»` → Ресёрч → отчёт в Google Docs.
- `«Поставь встречу завтра в 15:00»` → Ассистент → событие в календаре.
- `«Сделай договор аренды для Берлина с учётом немецкого права»` → pipeline Research → Lawyer.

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

- **MCP `failed` в `/mcp`** — проверить API-ключ в `.claude/settings.local.json`, перезапустить Claude Code.
- **Google Workspace 403** — проверить, что включены Sheets/Docs/Drive API в Google Cloud Console и пользователь добавлен в «Test users» OAuth consent screen.
- **Юрист сохраняет в Google Doc вместо PDF** — skills `pdf`/`docx` не установлены. Установить через `/plugin` или экспортировать из Google Docs (File → Download).
- **Координатор не показывает план перед pipeline** — пересмотреть формулировку в `CLAUDE.md`, раздел «Pipeline-протокол», пункт 1.

## Дальнейшее развитие

Out of scope текущего релиза: Email-агент (Gmail), транскрипция встреч, голосовой ввод, многопользовательский режим, веб-интерфейс. См. раздел 9 спецификации.