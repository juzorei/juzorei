<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <img src="assets/banner-light.png" width="100%" alt="juzorei — собственная Gitea как основа, GitHub как публичная витрина">
</picture>

<p align="center">
  <a href="https://git.juzorei.bond/juzorei"><b>Gitea</b></a> ·
  <a href="https://juzorei.pages.dev">Сайт</a> ·
  <a href="https://t.me/juzorei">Telegram</a> ·
  <a href="README.md">English</a>
</p>

## 01 · База — собственная Gitea

Все проекты живут на своей Gitea: **[git.juzorei.bond/juzorei](https://git.juzorei.bond/juzorei)**.

Это основной дом работ — по умолчанию репозитории приватные, а публичными они становятся выборочно, по мере того как проект вычищен и задокументирован. GitHub — только публичная витрина того, что готово сегодня.

Сейчас публично на Gitea:

| Репозиторий | Что это |
| --- | --- |
| [agent-toolkit](https://git.juzorei.bond/juzorei/agent-toolkit) | 11 CLI + skill-инструментов для диагностики агентов и репозиториев: логи, CI, флейки, вебхуки, HAR, MCP, навыки, UI Automation, зависимости, миграции, game RE. |
| [automation-showcases](https://git.juzorei.bond/juzorei/automation-showcases) | Публичные технические витрины систем автоматизации для PoE 2, Torchlight Infinite и Stalbroker. |
| [product-previews](https://git.juzorei.bond/juzorei/product-previews) | Публичные превью приватных продуктов: LeakRadar, Sigil и KeyScanner. |

## 02 · Как я работаю

Делаю автоматизацию на Python для софта, у которого нет API: игровые клиенты, сайты, десктопные приложения.

- **Экран** — сопоставление шаблонов OpenCV и OCR для интерфейсов, которые существуют только в пикселях.
- **Состояние** — чтение памяти процесса, цепочки указателей, смещения и AOB-сигнатуры там, где пикселей недостаточно.
- **Веб** — настоящий браузер через Playwright или Selenium, когда сайт закрыт авторизацией и анти-ботом.
- **Тесты** — pytest и TDD пишутся вместе с кодом; каждый инструмент проверяется на реальных данных, прежде чем ему можно верить.

## 03 · Публично на GitHub

### Агентские инструменты и навыки

| Репозиторий | Что делает |
| --- | --- |
| [game-re-skills](https://github.com/juzorei/game-re-skills) | Агентские навыки для реверса игр: цепочки указателей, AOB-сигнатуры, смещения Unreal/Unity, читалки памяти, восстановление после патчей. |
| [ci-autopsy](https://github.com/juzorei/ci-autopsy) | Диагностирует упавшие прогоны GitHub Actions: инфраструктурный шум, сломанный workflow или реальное падение теста. |
| [flakehunt](https://github.com/juzorei/flakehunt) | Охота на флейки: сначала докажи флейк, потом почини, потом докажи починку. |
| [migsentry](https://github.com/juzorei/migsentry) | Проверка безопасности миграций: ловит блокирующий или ломающий приложение DDL до деплоя. |
| [skilldoctor](https://github.com/juzorei/skilldoctor) | Аудит установленных агентских навыков: сломанные и перекрытые копии. |
| [uitree](https://github.com/juzorei/uitree) | Деревья UI Automation для Windows-приложений вместо скриншотов. |
| [harrecon](https://github.com/juzorei/harrecon) | Превращает HAR-дамп в инвентарь приватного API, схемы и типизированный клиент. |
| [loglens](https://github.com/juzorei/loglens) | Разбор логов: кластеризация шаблонов, серьёзность, всплески инцидентов. |
| [hookbench](https://github.com/juzorei/hookbench) | Тестирование вебхуков: перехват, проверка HMAC-подписей, реплей фикстур. |
| [bumpmap](https://github.com/juzorei/bumpmap) | Планы обновления зависимостей с классами риска и навык для мажорных апгрейдов. |
| [mcplens](https://github.com/juzorei/mcplens) | Прозрачный MCP stdio-прокси и аудит циклов/ошибок по живым трейсам и сохранённым транскриптам агентов. |

### Автоматизация, API и моды

| Репозиторий | Что делает |
| --- | --- |
| [tg-api-checker](https://github.com/juzorei/tg-api-checker) | Telegram-бот, проверяющий LLM-эндпоинты: какие модели реально отвечают, разбор ошибок, зашифрованная история ключей. |
| [xingchiapi-client](https://github.com/juzorei/xingchiapi-client) | Клиент XingchiAPI: авторег через Camoufox, Tor-транспорт, пул ключей и мост к Chat Completions. |
| [tokenburn](https://github.com/juzorei/tokenburn) | Мультиключевой расход квоты xingchiapi.com `/v1/responses` с калькулятором ожидаемой доходности. |
| [hmod-porter](https://github.com/juzorei/hmod-porter) | Превращает jar Java-мода Minecraft в контент-мод Horizon (`.hmod`) — блоки, предметы, рецепты, модели, текстуры. |

### Витрины

| Репозиторий | Что это |
| --- | --- |
| [stalbroker-showcase](https://github.com/juzorei/stalbroker-showcase) | Торговая автоматизация Stalcraft: скупка, разбиение стека на лоты, крафт и управление несколькими сессиями. |
| [poe-bot-showcase](https://github.com/juzorei/poe-bot-showcase) | Автоматизация Path of Exile 2 в разработке: маппинг, бой, инвентарь, атлас, рестокинг. |
| [torch-showcase](https://github.com/juzorei/torch-showcase) | Автоматизация Torchlight Infinite в разработке: логика кампании, навигация по navmesh, сборки. |

### Демо

| Репозиторий | Что показывает |
| --- | --- |
| [webhook-inbox-demo](https://github.com/juzorei/webhook-inbox-demo) | Подписанный вебхук-приёмник с дедупликацией в SQLite, проверкой времени и HTTP-интеграционными тестами. |
| [service-log-report-demo](https://github.com/juzorei/service-log-report-demo) | Валидация JSONL-логов сервиса и отчёт по задержкам и ошибкам в JSON или Markdown. |
| [api-report-demo](https://github.com/juzorei/api-report-demo) | Постраничный обход API с бюджетом страниц и отчёт по публичным репозиториям GitHub. |
| [html-catalog-demo](https://github.com/juzorei/html-catalog-demo) | Офлайн-парсер HTML-каталога с проверкой same-origin ссылок и фикстурами. |
| [csv-cleanup-demo](https://github.com/juzorei/csv-cleanup-demo) | Чистка CSV с дедупликацией, безопасными для таблиц ячейками и отчётом изменений. |
| [sqlite-crud-demo](https://github.com/juzorei/sqlite-crud-demo) | Валидируемый CRUD в SQLite с параметризованными запросами и офлайн-тестами. |

### Rust-проекты (AGPL-3.0)

Self-hosted проекты и инструменты на Rust под AGPL-3.0: документация, CI и тесты.

| Репозиторий | Что это |
| --- | --- |
| [ForgeTrace](https://github.com/juzorei/ForgeTrace) | Self-hosted аналитика GitHub, Gitea и Forgejo: история звёзд, traffic, релизы, дашборд, JSON API и SVG-бейджи. |
| [PulseDock](https://github.com/juzorei/PulseDock) | Cookieless-аналитика в одном Rust-бинарнике: SQLite, трекер, дашборд и JSON API. |
| [MetaHarbor](https://github.com/juzorei/MetaHarbor) | Приватный self-hosted метапоиск: Wikipedia, DuckDuckGo, Mojeek, Hacker News и Stack Overflow с bangs и JSON API. |
| [LetterLoom](https://github.com/juzorei/LetterLoom) | Локальное почтовое ядро: IMAP-синхронизация, SMTP с вложениями, поиск SQLite FTS5, JSON CLI и read-only MCP-сервер. |
| [VaultNest](https://github.com/juzorei/VaultNest) | Self-hosted E2E-шифрованная синхронизация секретов на Argon2id + XChaCha20-Poly1305 с версионированием. |
| [PeerScreen](https://github.com/juzorei/PeerScreen) | Браузерный просмотр удалённого экрана по WebSocket с опциональным управлением вводом. |
| [SpokenDesk](https://github.com/juzorei/SpokenDesk) | Голосовой desktop-агент для Windows и Linux: команды с экраном, цикл с vision-моделью, мышь/клавиатура и озвучка. |
| [AlwaysDesk](https://github.com/juzorei/AlwaysDesk) | Локальный always-on персональный AI-агент: журнал-память, фоновые задачи, проактивный ресёрч, субагенты, правила одобрений и веб-консоль. |
| [Cairn](https://github.com/juzorei/Cairn) | Локальный memory-engine на SQLite + FTS5 для AI-агентов: CLI и MCP stdio. |
| [RemoteDeck](https://github.com/juzorei/RemoteDeck) | Локальный менеджер подключений RDP, SSH, VNC, SFTP и Telnet с шифрованным хранением паролей. |
| [VoiceLens](https://github.com/juzorei/VoiceLens) | Read-only экранный/голосовой помощник: захват, WAV-запись, запросы к OpenAI-совместимому API и SVG-аннотации. |
| [LumenFetch](https://github.com/juzorei/LumenFetch) | Загрузка и обход страниц с извлечением Markdown/text/JSON, кэшем, ретраями и сжатием — без браузера. |
| [SubDesk](https://github.com/juzorei/SubDesk) | Windows CLI для изолированных child session: приложения и автоматизация не мешают основному столу. |

---

<p align="center">
  <a href="https://git.juzorei.bond/juzorei">Gitea — основная база</a> ·
  <a href="https://juzorei.pages.dev">juzorei.pages.dev</a> ·
  <a href="https://t.me/juzorei">Telegram</a>
</p>
