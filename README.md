<div align="center">

# Павел Довнар (Pavel Dounar)

### Backend-разработчик · Node.js / TypeScript · игровые серверы и распределённые системы

Студент 2 курса Technical Computer Science, Politechnika Wrocławska · Английский: B2+

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&pause=1500&color=FFB224&center=true&vCenter=true&width=640&lines=Backend+и+игровые+серверы;Транзакции%2C+очереди%2C+защита+от+дюпа;1352+теста+в+CI+на+настоящих+БД+и+брокерах)](https://github.com/ChevvyOkK)

[![Portfolio](https://img.shields.io/badge/Портфолио-chevvvkk.vercel.app-FFB224?style=for-the-badge&logo=vercel&logoColor=black)](https://chevvvkk.vercel.app)
[![CV RU](https://img.shields.io/badge/CV-RU%20PDF-3BE8C6?style=for-the-badge&logo=readme&logoColor=black)](https://github.com/ChevvyOkK/ChevvyOkK/blob/master/cv/Pavel_Dounar_CV_RU.pdf)
[![CV EN](https://img.shields.io/badge/CV-EN%20PDF-3BE8C6?style=for-the-badge&logo=readme&logoColor=black)](https://github.com/ChevvyOkK/ChevvyOkK/blob/master/cv/Pavel_Dounar_CV_EN.pdf)
[![Telegram](https://img.shields.io/badge/Telegram-%40Chevvyxd-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/Chevvyxd)
[![Email](https://img.shields.io/badge/Email-paveldounar%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:paveldounar@gmail.com)

</div>

## Главные проекты

У каждого есть CI, тесты на настоящих БД и брокерах и заметки к собеседованию с разбором решений.

<table>
<tr>
<td colspan="2" valign="top">

**[HookFlow](https://github.com/ChevvyOkK/hookflow)** — платформа надёжной доставки webhooks (B2B SaaS для разработчиков). Мультиарендность, API-ключи, transactional outbox на PostgreSQL, доставка с HMAC-подписью, ретраи через TTL-очереди RabbitMQ и dead-letter, защита от SSRF, rate limits на Redis, дашборд на Next.js. Замер в CI: 250 сообщений/с, p95 «принято → доставлено» 259 мс без потерь и дублей; 199 unit + 150 integration + 2 E2E теста.

![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/-RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)
![Redis](https://img.shields.io/badge/-Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Next.js](https://img.shields.io/badge/-Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)

</td>
</tr>
<tr>
<td colspan="2" valign="top">

**[MiniScript](https://github.com/ChevvyOkK/miniscript)** — свой язык программирования на C++20: лексер, парсер с восстановлением после ошибок, интерпретатор по дереву и компилятор в байткод со стековой VM, замыкания через upvalues, сборщик мусора mark-and-sweep с режимом стресс-теста. CI на gcc, clang и MSVC плюс ASan/UBSan/LSan. VM быстрее интерпретатора по дереву в 2.5–4.3 раза (fib(30): 644 → 149 мс); 94 теста.

![C++](https://img.shields.io/badge/-C%2B%2B20-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![CMake](https://img.shields.io/badge/-CMake-064F8C?style=flat-square&logo=cmake&logoColor=white)

</td>
</tr>
<tr>
<td colspan="2" valign="top">

**[SwarmArena 2.0 · netcode](https://github.com/ChevvyOkK/swarm-arena-netcode)** — авторитарный игровой сервер на C++20 поверх UDP: свой протокол с последовательностями и подтверждениями, handshake с challenge-токеном, дельта-снапшоты, поток сети и поток симуляции через lock-free SPSC-очереди. Боты с предсказанием и сверкой, интерполяцией и компенсацией лага; тесты сходимости при 0/5/20% потерь пакетов. Бенчмарк в CI: 500 ботов, тик p99 3.6 мс из бюджета 33 мс; 31 тест, сборки gcc/clang/MSVC + ASan/UBSan/TSan.

![C++](https://img.shields.io/badge/-C%2B%2B20-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![UDP](https://img.shields.io/badge/-UDP-555555?style=flat-square)

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[ragemp-rp-server](https://github.com/ChevvyOkK/ragemp-rp-server)**

Ролевой сервер для RAGE MP: вход, персонажи, инвентарь, банк, работа курьера, админка, тюрьма, серверный античит и Vue 3 CEF. Деньги и предметы не дюпаются: `SELECT ... FOR UPDATE`, журнал денег, 244 unit + 44 integration теста. Хеширование паролей вынесено в пул worker threads после того, как [нагрузочный тест](https://github.com/ChevvyOkK/rp-loadtest) показал p95 190 мс из-за bcrypt в основном потоке.

![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![MariaDB](https://img.shields.io/badge/-MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white)
![Redis](https://img.shields.io/badge/-Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Vue 3](https://img.shields.io/badge/-Vue%203-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white)

[![CI](https://github.com/ChevvyOkK/ragemp-rp-server/actions/workflows/ci.yml/badge.svg)](https://github.com/ChevvyOkK/ragemp-rp-server/actions/workflows/ci.yml)

</td>
<td width="50%" valign="top">

**[ragemp-admin-panel](https://github.com/ChevvyOkK/ragemp-admin-panel)**

Веб-панель администрирования и аналитика экономики поверх БД `ragemp-rp-server`: вход по JWT в `httpOnly`-cookie с RBAC 1–3, поиск и досье игрока, санкции (`kick`, `ban`, `jail`, `unjail`, `givemoney`) в транзакциях и команды в игру через RabbitMQ, живая SQL-сверка расхождений.

![NestJS](https://img.shields.io/badge/-NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![Vue 3](https://img.shields.io/badge/-Vue%203-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white)
![MariaDB](https://img.shields.io/badge/-MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/-RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)

[![CI](https://github.com/ChevvyOkK/ragemp-admin-panel/actions/workflows/ci.yml/badge.svg)](https://github.com/ChevvyOkK/ragemp-admin-panel/actions/workflows/ci.yml)

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[ragemp-discord-bridge](https://github.com/ChevvyOkK/ragemp-discord-bridge)**

Discord-бот для RP-сервера: репорты с ответами в игру, статистика тикетов, ленты античита, привязка аккаунта. Связь через RabbitMQ: подтверждения, dead-letter очередь, идемпотентность в SQL; 79 unit + 27 integration тестов.

![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![discord.js](https://img.shields.io/badge/-discord.js-5865F2?style=flat-square&logo=discord&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/-RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)
![MariaDB](https://img.shields.io/badge/-MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white)

[![CI](https://github.com/ChevvyOkK/ragemp-discord-bridge/actions/workflows/ci.yml/badge.svg)](https://github.com/ChevvyOkK/ragemp-discord-bridge/actions/workflows/ci.yml)

</td>
<td width="50%" valign="top">

**[fivem-rp-economy](https://github.com/ChevvyOkK/fivem-rp-economy)**

Ресурс экономики для FiveM: наличные, банк, предметы и передачи, которые нельзя задюпать. Работает через `oxmysql`-транзакции, другие ресурсы подключаются через exports, в том числе из Lua; 35 unit + 17 integration тестов.

![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![oxmysql](https://img.shields.io/badge/-oxmysql-2A2A2A?style=flat-square)
![MariaDB](https://img.shields.io/badge/-MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white)
![Lua](https://img.shields.io/badge/-Lua-2C2D72?style=flat-square&logo=lua&logoColor=white)

[![CI](https://github.com/ChevvyOkK/fivem-rp-economy/actions/workflows/ci.yml/badge.svg)](https://github.com/ChevvyOkK/fivem-rp-economy/actions/workflows/ci.yml)

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[fivem-rp-inventory](https://github.com/ChevvyOkK/fivem-rp-inventory)**

Серверный инвентарь для FiveM: слоты, вес, стаки, багажники и хранилища. Каждая операция в одной транзакции с блокировками по id и версией инвентаря; тест «20 одновременных перемещений не создают предметов»; 79 unit + 38 integration тестов.

[![CI](https://github.com/ChevvyOkK/fivem-rp-inventory/actions/workflows/ci.yml/badge.svg)](https://github.com/ChevvyOkK/fivem-rp-inventory/actions/workflows/ci.yml)

</td>
<td width="50%" valign="top">

**[rp-loadtest](https://github.com/ChevvyOkK/rp-loadtest)**

Нагрузочный тест бэкенда RP-сервера: виртуальные игроки по YAML-сценариям, p50/p95/p99, проверка денежного инварианта после прогона. Нашёл узкое место с bcrypt, исправление перенесено в сервер. 39 unit + 2 integration теста.

[![CI](https://github.com/ChevvyOkK/rp-loadtest/actions/workflows/ci.yml/badge.svg)](https://github.com/ChevvyOkK/rp-loadtest/actions/workflows/ci.yml)

</td>
</tr>
<tr>
<td colspan="2" valign="top">

**[menyoo-map-converter](https://github.com/ChevvyOkK/menyoo-map-converter)** — CLI: превращает карты Menyoo (XML `SpoonerPlacements`) в код для FiveM или RAGE MP, а также в JSON. Формат Menyoo разобран по исходникам, 24 теста. [![CI](https://github.com/ChevvyOkK/menyoo-map-converter/actions/workflows/ci.yml/badge.svg)](https://github.com/ChevvyOkK/menyoo-map-converter/actions/workflows/ci.yml)

</td>
</tr>
</table>

## Как я пишу код

- **Слои:** `events → service → repository`. Обработчики событий тонкие, бизнес-правила не зависят от игрового API и покрыты юнит-тестами, SQL живёт только в репозиториях.
- **Защита от дюпа:** деньги и предметы меняются в транзакциях, с блокировками строк в фиксированном порядке или условными `UPDATE`. Целостность проверяют интеграционные тесты на настоящей MariaDB, которые шлют запросы параллельно.
- **Клиенту не доверяем:** сервер сам проверяет аргументы, диапазоны и права, входящие события ограничены rate limit.
- **Документация:** в каждом проекте есть README и заметки к собеседованию с разбором решений и ограничений.

## Стек

**Языки** ![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![SQL](https://img.shields.io/badge/-SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white) ![Lua](https://img.shields.io/badge/-Lua-2C2D72?style=flat-square&logo=lua&logoColor=white) ![C++](https://img.shields.io/badge/-C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![Rust](https://img.shields.io/badge/-Rust-000000?style=flat-square&logo=rust&logoColor=white)

**Backend** ![Node.js](https://img.shields.io/badge/-Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![NestJS](https://img.shields.io/badge/-NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white) ![Kysely](https://img.shields.io/badge/-Kysely-1F2937?style=flat-square) ![discord.js](https://img.shields.io/badge/-discord.js-5865F2?style=flat-square&logo=discord&logoColor=white)

**Базы и очереди** ![MariaDB](https://img.shields.io/badge/-MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![SQLite](https://img.shields.io/badge/-SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![Redis](https://img.shields.io/badge/-Redis-DC382D?style=flat-square&logo=redis&logoColor=white) ![RabbitMQ](https://img.shields.io/badge/-RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)

**GTA MP** ![RAGE MP](https://img.shields.io/badge/-RAGE%20MP-000000?style=flat-square) ![FiveM](https://img.shields.io/badge/-FiveM-F40552?style=flat-square) ![oxmysql](https://img.shields.io/badge/-oxmysql-2A2A2A?style=flat-square)

**Frontend** ![Vue 3](https://img.shields.io/badge/-Vue%203-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white) ![React](https://img.shields.io/badge/-React-61DAFB?style=flat-square&logo=react&logoColor=black) ![Next.js](https://img.shields.io/badge/-Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/-Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

**Инструменты** ![Git](https://img.shields.io/badge/-Git-F05032?style=flat-square&logo=git&logoColor=white) ![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/-GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Vitest](https://img.shields.io/badge/-Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white) ![Linux](https://img.shields.io/badge/-Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

## Другие проекты

| Проект | Что это | Стек |
| --- | --- | --- |
| **[DevFlow Studio](https://github.com/ChevvyOkK/devflow-studio)** ([релиз](https://github.com/ChevvyOkK/devflow-studio/releases/tag/v0.1.0)) | Desktop-планировщик задач, заметок и кода: автосохранение в SQLite, полнотекстовый поиск, undo/redo | C++20, Qt 6, SQLite |
| **[SkillForge](https://github.com/ChevvyOkK/skillforge)** ([демо](https://skillforge-rouge-six.vercel.app)) | Сервис дорожных карт обучения: JWT в httpOnly-cookie, ротация refresh-токенов, rate limiting | Next.js, NestJS, PostgreSQL, Prisma |
| **[EvoSim](https://github.com/ChevvyOkK/evosim)** ([демо](https://evosim-chevvy-okda.vercel.app)) | Симулятор искусственной жизни: генетический алгоритм и нейросети на Rust в WebAssembly | Rust, WebAssembly, React |
| **[SwarmArena (v1)](https://github.com/ChevvyOkK/swarm-arena-server)** | Первая версия арены: axum, WebSocket, авторитетный тик 20 Гц | Rust, axum, WebSocket |
| **[Glowshard](https://github.com/ChevvyOkK/glowshard)** | Браузерный рогалик: волны, босс, ежедневный забег по общему сиду, детерминированная симуляция; 57 тестов | TypeScript, Canvas, WebAudio |
| **[rp-anticheat-analytics](https://github.com/ChevvyOkK/rp-anticheat-analytics)** | События античита из RabbitMQ в ClickHouse, правила аномалий, дашборд | Fastify, ClickHouse, Vue 3 |
| **[rp-server-manager](https://github.com/ChevvyOkK/rp-server-manager)** | Десктоп-менеджер игрового сервера: процесс, логи, конфиг, бэкапы БД | Tauri 2, Rust, Vue 3 |
| **[statusforge](https://github.com/ChevvyOkK/statusforge)** | Serverless статус-страница: проверки по cron в GitHub Actions, git как хранилище | JavaScript, GitHub Actions |
| **[portfolio-site](https://github.com/ChevvyOkK/portfolio-site)** ([сайт](https://chevvvkk.vercel.app)) | Сайт-портфолио с процедурной 3D-топологией, интерактивным разбором антидюпа и SSG (RU/EN) | Next.js, Three.js, Tailwind CSS |
