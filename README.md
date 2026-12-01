<div align="center">

# Павел Довнар (Pavel Dounar)

### Backend-разработчик · Node.js / TypeScript · GTA 5 RP (RAGE MP, FiveM)

Студент Technical Computer Science, Politechnika Wrocławska · Английский: B2+

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&pause=1500&color=6366F1&center=true&vCenter=true&width=620&lines=Серверная+часть+для+GTA+5+RP;Транзакции%2C+блокировки%2C+защита+от+дюпа;Тесты+на+настоящих+MariaDB+и+RabbitMQ)](https://github.com/ChevvyOkK)

[![Portfolio](https://img.shields.io/badge/Портфолио-portfolio--site--tau--three--91.vercel.app-6366f1?style=for-the-badge&logo=vercel&logoColor=white)](https://portfolio-site-tau-three-91.vercel.app)
[![Telegram](https://img.shields.io/badge/Telegram-%40Chevvyxd-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/Chevvyxd)
[![Email](https://img.shields.io/badge/Email-paveldounar%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:paveldounar@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-ChevvyOkK-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ChevvyOkK)

</div>

## Главные проекты

Все четыре про серверную часть GTA 5 RP; у каждого есть CI, тесты и заметки к собеседованию.

<table>
<tr>
<td width="50%" valign="top">

**[ragemp-rp-server](https://github.com/ChevvyOkK/ragemp-rp-server)**

Ролевой сервер для RAGE MP: вход, персонажи, инвентарь, банк, работа курьера, админка, серверный античит. Деньги и предметы не дюпаются: транзакции с `SELECT ... FOR UPDATE`, журнал денег, тесты на MariaDB.

![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![MariaDB](https://img.shields.io/badge/-MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white)
![Redis](https://img.shields.io/badge/-Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Vue 3](https://img.shields.io/badge/-Vue%203-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white)

[![CI](https://github.com/ChevvyOkK/ragemp-rp-server/actions/workflows/ci.yml/badge.svg)](https://github.com/ChevvyOkK/ragemp-rp-server/actions/workflows/ci.yml)

</td>
<td width="50%" valign="top">

**[ragemp-discord-bridge](https://github.com/ChevvyOkK/ragemp-discord-bridge)**

Discord-бот для RP-сервера: репорты с ответами в игру, статистика тикетов, ленты античита, привязка аккаунта. Связь через RabbitMQ: подтверждения, dead-letter очередь, повторная доставка не создаёт дублей.

![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![discord.js](https://img.shields.io/badge/-discord.js-5865F2?style=flat-square&logo=discord&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/-RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)
![MariaDB](https://img.shields.io/badge/-MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white)

[![CI](https://github.com/ChevvyOkK/ragemp-discord-bridge/actions/workflows/ci.yml/badge.svg)](https://github.com/ChevvyOkK/ragemp-discord-bridge/actions/workflows/ci.yml)

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[fivem-rp-economy](https://github.com/ChevvyOkK/fivem-rp-economy)**

Ресурс экономики для FiveM: наличные, банк, предметы и передачи, которые нельзя задюпать. Работает через oxmysql-транзакции, другие ресурсы подключаются через exports, в том числе из Lua.

![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![oxmysql](https://img.shields.io/badge/-oxmysql-2A2A2A?style=flat-square)
![MariaDB](https://img.shields.io/badge/-MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white)
![Lua](https://img.shields.io/badge/-Lua-2C2D72?style=flat-square&logo=lua&logoColor=white)

[![CI](https://github.com/ChevvyOkK/fivem-rp-economy/actions/workflows/ci.yml/badge.svg)](https://github.com/ChevvyOkK/fivem-rp-economy/actions/workflows/ci.yml)

</td>
<td width="50%" valign="top">

**[menyoo-map-converter](https://github.com/ChevvyOkK/menyoo-map-converter)**

CLI: превращает карты Menyoo (XML `SpoonerPlacements`) в код для FiveM или RAGE MP, а также в JSON. Формат Menyoo разобран и описан в репозитории.

![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/-Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Vitest](https://img.shields.io/badge/-Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)

[![CI](https://github.com/ChevvyOkK/menyoo-map-converter/actions/workflows/ci.yml/badge.svg)](https://github.com/ChevvyOkK/menyoo-map-converter/actions/workflows/ci.yml)

</td>
</tr>
</table>

## Как я пишу код

- **Слои:** `events → service → repository`. Обработчики событий тонкие, бизнес-правила не зависят от игрового API и покрыты юнит-тестами, SQL живёт только в репозиториях.
- **Защита от дюпа:** деньги и предметы меняются в транзакциях, с блокировками строк или условными `UPDATE`. Целостность проверяют интеграционные тесты на настоящей MariaDB, которые шлют запросы параллельно.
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

| Проект                                                                                                                     | Что это                                                                                         | Стек                                |
| -------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------- |
| **[DevFlow Studio](https://github.com/ChevvyOkK/devflow-studio)** ([релиз](https://github.com/ChevvyOkK/devflow-studio/releases/tag/v0.1.0)) | Desktop-планировщик задач, заметок и кода: автосохранение в SQLite, полнотекстовый поиск, undo/redo | C++20, Qt 6, SQLite                |
| **[SkillForge](https://github.com/ChevvyOkK/skillforge)** ([демо](https://skillforge-rouge-six.vercel.app))                | Сервис дорожных карт обучения: JWT в httpOnly-cookie, ротация refresh-токенов, rate limiting    | Next.js, NestJS, PostgreSQL, Prisma |
| **[EvoSim](https://github.com/ChevvyOkK/evosim)** ([демо](https://evosim-chevvy-okda.vercel.app))                          | Симулятор искусственной жизни: генетический алгоритм и нейросети на Rust в WebAssembly          | Rust, WebAssembly, React            |
| **[AetherAgency](https://github.com/ChevvyOkK/aether-agency)** ([демо](https://aether-agency-green.vercel.app))            | Лендинг диджитал-студии на чистом HTML/CSS/JS: canvas-частицы, калькулятор стоимости            | HTML, CSS, JS                       |
| **[NexusPC](https://github.com/ChevvyOkK/nexuspc)** ([демо](https://nexuspc-kappa.vercel.app))                             | E-commerce прототип: каталог с фильтрами, поиск, корзина на localStorage                        | HTML, CSS, JS                       |
| **[portfolio-site](https://github.com/ChevvyOkK/portfolio-site)** ([сайт](https://portfolio-site-tau-three-91.vercel.app)) | Мой сайт-портфолио с переключателем перспективы и SSG-рендером                                  | Next.js, TypeScript, Tailwind CSS   |
