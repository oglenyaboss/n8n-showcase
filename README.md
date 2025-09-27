# AI-Powered Personal Operating System (n8n Showcase)

Комплексная система автоматизации, которая планирует день, отслеживает прогресс, анализирует продуктивность и доставляет ежедневные инсайты с помощью AI.

## Визуальная схема архитектуры

```mermaid
graph TD
    subgraph "Планирование (Утро)"
        A[Schedule: 8 AM] --> B(Daily Briefing);
        B --> C{Собирает задачи из Notion & GitHub};
        B --> D{Анализирует новости и погоду};
        C --> E[AI Planner];
        E --> F[Google Calendar: Создает события];
        F & D --> G[Telegram: Отправляет утренний брифинг];
    end

    subgraph "Исполнение и Рефлексия (Вечер)"
        H[Schedule: 8 PM] --> I(Evening Briefing);
        I --> J{Запрашивает статус задач};
        J --> K[Telegram: Кнопки '✅ Завершено' / '🤔 Обсудить'];
    end

    subgraph "Обработка и Аналитика (В реальном времени и Ночь)"
        L(Telegram Handler - Webhook);
        K --> L;
        L -- '✅ Завершено' --> M[API: Обновляет статус в Notion/GitHub];
        L -- '🤔 Обсудить' --> N{AI-агент суммирует комментарий};
        N --> O[API: Добавляет комментарий в Notion/GitHub];

        P[Schedule: 9 PM] --> Q(Daily Log Writer);
        Q --> R{Агрегирует данные из RescueTime, Calendar, Notion, GitHub};
        R --> S[AI Coach: Генерирует итоги и рекомендации];
        S --> T[Notion: Записывает дневной лог];
        T --> U(Weekly Review);
        U --> V[AI Analyst: Генерирует недельный отчет];
        V --> W[Notion: Записывает недельный отчет];
    end

    G --> I;
```

## Ключевые возможности

- **Интеллектуальное планирование дня.** Gemini анализирует задачи из Notion и GitHub, переводит их на русский язык, соблюдает рабочие окна и ограничения и автоматически создает события в Google Calendar.
- **Замкнутый цикл обратной связи.** Telegram-бот с инлайн-кнопками фиксирует факт выполнения или запроса на обсуждение, мгновенно синхронизируя статусы в Notion и GitHub через вебхуки.
- **AI-ассистент для рефлексии.** Обработчик превращает голосовые и текстовые ответы в лаконичные отчеты тимлида, которые автоматически добавляются к задачам и в базу знаний.
- **Автоматизированная аналитика и коучинг.** Система собирает метрики из RescueTime, календаря и таск-трекеров, подсчитывает KPI и формирует персональные рекомендации — ежедневно и еженедельно.
- **Мульти-API интеграция.** n8n оркестрирует REST, GraphQL и вебхуки, объединяя Pirate Weather, Reddit, IMAP, Google Workspace, Notion, GitHub и Telegram в единый контур.

## Как это работает: жизненный цикл

- **Этап 1: Планирование (Утро).** `daily breefing` стартует по расписанию в 08:00, собирает задачи из Notion и GitHub, выделяет TaskID, анализирует почту и Reddit/Hacker News, подтягивает прогноз погоды Pirate Weather и просчитывает расписание с помощью Google Gemini. После валидации план записывается в Google Calendar и отправляется в Telegram вместе с AI-сводками по новостям и почте.
- **Этап 2: Исполнение и рефлексия (Вечер).** В 20:00 `evening breefing` вытягивает события за день из календаря и инициирует диалог в Telegram. Пользователь отвечает кнопками «Done» или «Discuss», после чего `handler` обновляет статусы в Notion/GitHub и запрашивает у пользователя комментарий. AI суммирует рефлексию и добавляет комментарии прямо в таск-трекеры.
- **Этап 3: Анализ и отчетность (Ночь).** В 21:00 `Daily Log Writer` сопоставляет запланированные и выполненные задачи, агрегирует фокус-время и отвлечения из RescueTime, расчет KPI и формирует отчеты силами Gemini. Дневной лог сохраняется в Notion и отправляется в Telegram. По пятницам `Weekly Review` собирает недельные данные, вычисляет тренды и записывает обзор в Notion.

## Технологический стек

- **Оркестратор:** n8n
- **AI:** Google Gemini Pro / Flash
- **Источники задач:** Notion, GitHub (GraphQL API)
- **Календарь:** Google Calendar
- **Интерфейс:** Telegram Bot API
- **Аналитика:** RescueTime API, Pirate Weather API, RSS/Reddit
- **Хранилище данных:** Notion Database
- **Язык для кастомной логики:** JavaScript (Node.js внутри Code-ноды)

## Описание воркфлоу

- **`daily breefing.json`** (файл `daily breefing(5).json`): Утренний раннер. Стекает задачи и метаданные, получает ввод от Gemini для расписания, создает события в календаре и отправляет погодный/почтовый/новостной брифинг в Telegram.
- **`evening breefing.json`** (файл `evening breefing(4).json`): Вечерний чекпоинт. Запрашивает статус задач через Telegram, прикрепляет инлайн-кнопки и переводит отклик в обновление статусов Notion/GitHub.
- **`handler.json`** (файл `handler(4).json`): Телеграм-вебхук. Разбирает callback-кнопки и текстовые ответы, дергает GitHub GraphQL и Notion API, а также использует Gemini для сжатых резюме в карточки.
- **`Daily Log Writer.json`** (файл `Daily Log Writer(3).json`): Ночной аналитик. Сравнивает план и факт, подтягивает фокус-метрики из RescueTime, формирует коучинг-советы от AI, сохраняет дневной лог в Notion и шлет сводку в Telegram.
- **`Weekly Review.json`** (файл `Weekly Review(1).json`): Недельный обзор. Ищет записи дневников за неделю, агрегирует KPI, считает фокус-скор и генерирует аналитический отчет для базы Weekly Review в Notion.

## Установка и настройка

1. Зарегистрируйте аккаунты во всех сервисах: Notion, GitHub, Google Workspace, Telegram Bot, RescueTime, Pirate Weather и Gemini API.
2. Создайте соответствующие Credentials в n8n (OAuth2/Token) и привяжите их к узлам воркфлоу.
3. Вынесите чувствительные данные в переменные окружения n8n или `.env` файл. Пример переменных:
   ```bash
   NOTION_TASK_DATABASE_ID=xxxxxxxxxxxxxxxxxxxx
   NOTION_DAILY_LOG_DATABASE_ID=xxxxxxxxxxxxxxxxxxxx
   NOTION_WEEKLY_REVIEW_DATABASE_ID=xxxxxxxxxxxxxxxxxxxx
   GITHUB_PROJECT_ID=PVT_xxxxxxxxx
   GITHUB_STATUS_FIELD_ID=xxxxxxxxx
   GITHUB_DONE_OPTION_ID=xxxxxxxxx
   GITHUB_REPO_SLUG=your-org/your-repo
   TELEGRAM_BOT_TOKEN=xxxxxxxxxxxxxxxxxxxx
   TELEGRAM_CHAT_ID=123456789
   TELEGRAM_WEBHOOK_ID=xxxxxxxxxxxxxxxxxxxx
   RESCUETIME_API_KEY=xxxxxxxxxxxxxxxxxxxx
   PIRATE_WEATHER_API_KEY=xxxxxxxxxxxxxxxxxxxx
   GEMINI_API_KEY=xxxxxxxxxxxxxxxxxxxx
   GOOGLE_CALENDAR_ID=your.email@gmail.com
   TIMEZONE=Asia/Krasnoyarsk
   ```
4. Импортируйте JSON-файлы воркфлоу в n8n, обновите ID баз и календарей под свой рабочий контур и включите расписания.
5. Убедитесь, что вебхук Telegram доступен извне (n8n Cloud, туннель или Reverse Proxy) — без него интерактивный цикл не будет замыкаться.
