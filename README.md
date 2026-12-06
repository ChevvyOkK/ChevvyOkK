# Pavel Dounar

**Backend software engineer · TypeScript and Node.js · data, messaging, and game servers**

I build services where consistency, concurrency, and failure recovery matter. I study Technical Computer Science at Wrocław University of Science and Technology.

[Portfolio](https://chevvvkk.vercel.app/en) · [Project catalog](https://chevvvkk.vercel.app/en/projects) · [English CV](./cv/Pavel_Dounar_CV_EN.pdf) · [Russian CV](./cv/Pavel_Dounar_CV_RU.pdf) · [CV — Systems (EN)](./cv/Pavel_Dounar_CV_Systems_EN.pdf)

## Selected engineering work

| Project | Engineering decision | Evidence |
| --- | --- | --- |
| [HookFlow](https://github.com/ChevvyOkK/hookflow) | A PostgreSQL transactional outbox separates accepting a webhook from delivery through RabbitMQ. Delivery is at least once, with signed requests and a stable identifier for deduplication by receivers. | [Delivery guarantees](https://github.com/ChevvyOkK/hookflow/blob/main/docs/adr/0004-retry-jitter-and-delivery-guarantees.md) · [PostgreSQL, RabbitMQ, Redis and browser tests](https://github.com/ChevvyOkK/hookflow/actions/runs/46777814354) |
| [MiniScript](https://github.com/ChevvyOkK/miniscript) | A C++20 language with a tree-walking interpreter and a stack-based bytecode VM. It supports lexical closures, has a REPL, and uses a mark-and-sweep collector in the VM. | [Language specification](https://github.com/ChevvyOkK/miniscript/blob/main/docs/language.md) · [Bytecode documentation](https://github.com/ChevvyOkK/miniscript/blob/main/docs/bytecode.md) · [Compiler matrix and sanitizers](https://github.com/ChevvyOkK/miniscript/actions/runs/46875757332) |
| [SwarmArena Netcode](https://github.com/ChevvyOkK/swarm-arena-netcode) | A C++20 authoritative server over UDP with delta snapshots, client prediction, and server reconciliation. A network conditioner lets the headless client exercise packet loss and delay. | [Protocol](https://github.com/ChevvyOkK/swarm-arena-netcode/blob/main/docs/protocol.md) · [Network tests, sanitizers and benchmarks](https://github.com/ChevvyOkK/swarm-arena-netcode/actions/runs/46881927981) · [Earlier Rust/WebSocket server](https://github.com/ChevvyOkK/swarm-arena-server) |
| [RAGE MP Roleplay Ecosystem](https://github.com/ChevvyOkK/ragemp-rp-server) | A game backend that uses database transactions and row locks for economy and inventory operations. The companion dashboard and Discord bridge integrate through RabbitMQ. | [Server architecture](https://github.com/ChevvyOkK/ragemp-rp-server#архитектура) · [Admin panel](https://github.com/ChevvyOkK/ragemp-admin-panel) · [Discord bridge](https://github.com/ChevvyOkK/ragemp-discord-bridge) · [Load-test methodology](https://github.com/ChevvyOkK/rp-loadtest#методика-измерения) |

The independent [FiveM inventory resource](https://github.com/ChevvyOkK/fivem-rp-inventory) applies similar concurrency rules to inventory moves and validates them with integration tests against MariaDB.

## Other work

- [DevFlow Studio](https://github.com/ChevvyOkK/devflow-studio) — Qt desktop workspace for tasks and notes, with SQLite search and undo/redo. [Release](https://github.com/ChevvyOkK/devflow-studio/releases/tag/v0.1.0)
- [EvoSim](https://github.com/ChevvyOkK/evosim) — artificial-life simulation with a Rust/WebAssembly engine. [Browser demo](https://evosim-chevvy-okda.vercel.app)
- [envcheck](https://github.com/ChevvyOkK/envcheck) — Rust CLI that validates environment configuration against a schema. [Release](https://github.com/ChevvyOkK/envcheck/releases/tag/v0.1.0)

## Contact

[Email](mailto:paveldounar@gmail.com) · [Telegram](https://t.me/Chevvyxd)
