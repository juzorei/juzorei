<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <img src="assets/banner-light.png" width="100%" alt="juzorei — self-hosted Gitea as the base, GitHub as the public showcase">
</picture>

<p align="center">
  <a href="https://git.juzorei.bond/juzorei"><b>Gitea</b></a> ·
  <a href="https://juzorei.pages.dev">Website</a> ·
  <a href="https://t.me/juzorei">Telegram</a> ·
  <a href="README.ru.md">Русский</a>
</p>

## 01 · Base — my own Gitea

All projects live on a self-hosted Gitea: **[git.juzorei.bond/juzorei](https://git.juzorei.bond/juzorei)**.

It is the primary home of the work — private by default, with repositories opened to the public selectively as they are cleaned up and documented. GitHub is the public showcase for what is ready today.

Public on Gitea right now:

| Repository | What it is |
| --- | --- |
| [agent-toolkit](https://git.juzorei.bond/juzorei/agent-toolkit) | 11 CLI + skill tools for agent and repository diagnostics: logs, CI, flakes, webhooks, HAR, MCP, skills, UI Automation, dependencies, migrations, game RE. |
| [automation-showcases](https://git.juzorei.bond/juzorei/automation-showcases) | Public technical showcases of automation systems for PoE 2, Torchlight Infinite and Stalbroker. |
| [product-previews](https://git.juzorei.bond/juzorei/product-previews) | Public previews of private products: LeakRadar, Sigil and KeyScanner. |

## 02 · How I work

I build automation in Python for software that has no API: game clients, websites, desktop apps.

- **Screen** — OpenCV template matching and OCR for interfaces that exist only as pixels.
- **State** — process memory reading, pointer chains, offsets and AOB signatures where pixels are not enough.
- **Web** — a real browser through Playwright or Selenium when a site hides behind auth and anti-bot.
- **Tests** — pytest and TDD written alongside the code; every tool is checked against real data before it is trusted.

## 03 · Public on GitHub

### Agent tooling & skills

| Repository | What it does |
| --- | --- |
| [game-re-skills](https://github.com/juzorei/game-re-skills) | Agent skills for game reverse engineering: pointer chains, AOB signatures, Unreal/Unity offsets, memory readers, patch-day recovery. |
| [ci-autopsy](https://github.com/juzorei/ci-autopsy) | Diagnoses failed GitHub Actions runs: infra noise, broken workflow or real test failure. |
| [flakehunt](https://github.com/juzorei/flakehunt) | Flaky-test hunting: prove the flake before fixing it, prove the fix after. |
| [migsentry](https://github.com/juzorei/migsentry) | Migration safety review: catches locking or app-breaking DDL before deploy. |
| [skilldoctor](https://github.com/juzorei/skilldoctor) | Audits agent skill installations for broken and shadowed skills. |
| [uitree](https://github.com/juzorei/uitree) | UI Automation trees for Windows desktop apps, instead of screenshots. |
| [harrecon](https://github.com/juzorei/harrecon) | Turns a HAR capture into a private API's inventory, schemas and a typed client. |
| [loglens](https://github.com/juzorei/loglens) | Log triage: template clustering, severity, incident spikes. |
| [hookbench](https://github.com/juzorei/hookbench) | Webhook integration testing: capture, verify HMAC signatures, replay fixtures. |
| [bumpmap](https://github.com/juzorei/bumpmap) | Dependency upgrade plans with risk classes and the skill that lands breaking majors. |
| [mcplens](https://github.com/juzorei/mcplens) | Transparent MCP stdio proxy plus loop/error audit over live traces and saved agent transcripts. |

### Automation, APIs & mods

| Repository | What it does |
| --- | --- |
| [tg-api-checker](https://github.com/juzorei/tg-api-checker) | Telegram bot that probes LLM API endpoints: which models actually answer, error breakdown, encrypted key history. |
| [xingchiapi-client](https://github.com/juzorei/xingchiapi-client) | XingchiAPI client: Camoufox autoreg, Tor transport, key pool and Chat Completions bridge. |
| [tokenburn](https://github.com/juzorei/tokenburn) | Multi-key quota drain for xingchiapi.com `/v1/responses` with an expected-value calculator. |
| [hmod-porter](https://github.com/juzorei/hmod-porter) | Turns a Java Minecraft mod jar into a Horizon content mod (`.hmod`) — blocks, items, recipes, models, textures. |

### Showcases

| Repository | What it is |
| --- | --- |
| [stalbroker-showcase](https://github.com/juzorei/stalbroker-showcase) | Stalcraft trading automation: buying, stack-split listings, crafting and multi-session control. |
| [poe-bot-showcase](https://github.com/juzorei/poe-bot-showcase) | Path of Exile 2 automation in development: mapping, combat, inventory, Atlas, restocking. |
| [torch-showcase](https://github.com/juzorei/torch-showcase) | Torchlight Infinite automation in development: campaign logic, navmesh navigation, builds. |

### Demos

| Repository | What it shows |
| --- | --- |
| [webhook-inbox-demo](https://github.com/juzorei/webhook-inbox-demo) | Signed webhook receiver with SQLite deduplication, timestamp validation and HTTP integration tests. |
| [service-log-report-demo](https://github.com/juzorei/service-log-report-demo) | Validated JSONL service logs to latency and error reports in JSON or Markdown. |
| [api-report-demo](https://github.com/juzorei/api-report-demo) | Bounded API pagination and a public GitHub repository report. |
| [html-catalog-demo](https://github.com/juzorei/html-catalog-demo) | Offline HTML catalog parser with same-origin links and fixtures. |
| [csv-cleanup-demo](https://github.com/juzorei/csv-cleanup-demo) | CSV cleanup with deduplication, spreadsheet-safe cells and a change report. |
| [sqlite-crud-demo](https://github.com/juzorei/sqlite-crud-demo) | Validated SQLite CRUD with parameterized queries and offline tests. |

---

<p align="center">
  <a href="https://git.juzorei.bond/juzorei">Gitea — main base</a> ·
  <a href="https://juzorei.pages.dev">juzorei.pages.dev</a> ·
  <a href="https://t.me/juzorei">Telegram</a>
</p>
