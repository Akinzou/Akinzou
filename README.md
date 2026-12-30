<a href="https://yelon.dev">
  <img src="./assets/header.svg" alt="Wiktor Jeleń, Backend &amp; Platform Engineer, Cracow, Poland. Open to new roles: root@yelon.dev" width="100%">
</a>

<p align="center">
  <a href="https://yelon.dev"><img src="https://img.shields.io/badge/yelon.dev-07070d?style=for-the-badge&logo=googlechrome&logoColor=00f0ff" alt="yelon.dev"></a>
  <a href="https://www.linkedin.com/in/yelon/"><img src="https://img.shields.io/badge/LinkedIn-yelon-07070d?style=for-the-badge&labelColor=07070d&color=1c1c30" alt="LinkedIn"></a>
  <a href="mailto:root@yelon.dev"><img src="https://img.shields.io/badge/root@yelon.dev-07070d?style=for-the-badge&logo=minutemailer&logoColor=ff00a0" alt="Email root@yelon.dev"></a>
</p>

I'm **Wiktor Jeleń**, a backend and platform engineer based in Cracow, Poland. I build multi-tenant production systems, infrastructure and security-critical backends. On the quant side I wrote two open-source trading libraries: [PythonMetaTrader5](https://github.com/Akinzou/MetaTrader5-Python) for the MetaTrader 5 API, with about 45,000 PyPI downloads, and [CapitalCom](https://github.com/Akinzou/CapitalCom), a Python client for the Capital.com broker API, with over 10,000.

I start from architecture, invariants and failure modes, then write the code and prove it with tests and CI. I work AI-native every day with Claude Code, OpenAI Codex and Antigravity.

Most of my commercial code is in private client repositories; [yelon.dev](https://yelon.dev) describes those systems.

> **Open to new roles:** backend, platform or automation engineering, in Cracow or remote. Write to [root@yelon.dev](mailto:root@yelon.dev).

## Open source

**Contributions**

| Project | What I did |
| --- | --- |
| [**mcp-remote**](https://github.com/punkpeye/mcp-remote)<br>[![Stars](https://img.shields.io/github/stars/punkpeye/mcp-remote?color=bf00ff&labelColor=07070d)](https://github.com/punkpeye/mcp-remote) | Connects local MCP clients to remote MCP servers (TypeScript). [Merged fix](https://github.com/punkpeye/mcp-remote/pull/432), released in 0.20.0: after a network drop of a few seconds the client stopped getting server notifications for good; now the stream is reopened.<br>[![npm downloads](https://img.shields.io/npm/dw/mcp-remote?color=00f0ff&labelColor=07070d)](https://www.npmjs.com/package/mcp-remote) |
| [**mcp-proxy**](https://github.com/punkpeye/mcp-proxy)<br>[![Stars](https://img.shields.io/github/stars/punkpeye/mcp-proxy?color=bf00ff&labelColor=07070d)](https://github.com/punkpeye/mcp-proxy) | HTTP and SSE proxy for MCP servers that use stdio (TypeScript). [Merged fix](https://github.com/punkpeye/mcp-proxy/pull/146), released in 6.11.9: requests longer than 60 seconds were always cut off in `startStdioServer`; now the limit can be set.<br>[![npm downloads](https://img.shields.io/npm/dw/mcp-proxy?color=00f0ff&labelColor=07070d)](https://www.npmjs.com/package/mcp-proxy) |
| [**mcpc**](https://github.com/apify/mcpc)<br>[![Stars](https://img.shields.io/github/stars/apify/mcpc?color=bf00ff&labelColor=07070d)](https://github.com/apify/mcpc) | Command-line MCP client by Apify (TypeScript). [Merged fix](https://github.com/apify/mcpc/pull/554): a `--timeout` set for one command also cut off other commands running on the same session; now it applies only to its own request. |
| [**kapso**](https://github.com/Leeroo-AI/kapso)<br>[![Stars](https://img.shields.io/github/stars/Leeroo-AI/kapso?color=bf00ff&labelColor=07070d)](https://github.com/Leeroo-AI/kapso) | Engine by Leeroo that runs experiments toward an objective and deploys the best solution (Python). [Merged fix](https://github.com/Leeroo-AI/kapso/pull/265): `kapso deploy --start` could hang until the server exited when `start.sh` left the server on its own output; now the script's timeout ends it. |
| [**agentbus**](https://github.com/StaysUp/agentbus)<br>[![Stars](https://img.shields.io/github/stars/StaysUp/agentbus?labelColor=07070d&color=bf00ff)](https://github.com/StaysUp/agentbus) | Gateway for coding agents (Go). [Fix on main](https://github.com/StaysUp/agentbus/commit/614dfae552), released in 0.7.1: session replay failed when a later prompt ran a Claude Code slash command or skill; now those turns replay. |
| [**ros2_medkit**](https://github.com/selfpatch/ros2_medkit)<br>[![Stars](https://img.shields.io/github/stars/selfpatch/ros2_medkit?color=bf00ff&labelColor=07070d)](https://github.com/selfpatch/ros2_medkit) | Diagnostics gateway for ROS 2 robots (C++). [Merged fix](https://github.com/selfpatch/ros2_medkit/pull/775) in the fault manager: a snapshot topic whose publisher starts after the node used to be skipped for good; now it is picked up as soon as the graph reports its type. |

**My projects**

| Project | What it does |
| --- | --- |
| [**PythonMetaTrader5**](https://github.com/Akinzou/MetaTrader5-Python) | Python layer over the MetaTrader 5 API for algorithmic trading: order normalization, full retcode handling, safeguards for live accounts. 100% line and branch coverage.<br>[![Downloads](https://static.pepy.tech/badge/pythonmetatrader5)](https://pepy.tech/project/pythonmetatrader5) [![PyPI](https://img.shields.io/pypi/v/PythonMetaTrader5?color=00f0ff&labelColor=07070d)](https://pypi.org/project/PythonMetaTrader5/) |
| [**TradeLockerBot**](https://github.com/Akinzou/TradeLockerBot) | FastAPI service that turns TradingView alerts into TradeLocker orders. The webhook path is a random secret printed once at startup. Ships as a Docker image on GHCR, built by GitHub Actions. 99% test coverage. |
| [**CapitalCom**](https://github.com/Akinzou/CapitalCom) | Python client for the Capital.com REST and WebSocket API. A scheduled CI job runs contract tests on a Capital.com demo account that open and close real positions. 98% test coverage.<br>[![Downloads](https://static.pepy.tech/badge/capitalcom)](https://pepy.tech/project/capitalcom) [![PyPI](https://img.shields.io/pypi/v/capitalcom?color=00f0ff&labelColor=07070d)](https://pypi.org/project/capitalcom/) |
| [**GeeeTech A10M toolhead**](https://github.com/Akinzou/GeeeTech-A10M-Yelon-FrankensteinBuild) | Direct-drive toolhead for a 3D printer, with cooling ducts designed using CFD and a vibration check in FEA. In simulation, air below the nozzle is about 2.2× faster than with the stock ducts. [Rotatable 3D airflow model](https://akinzou.github.io/GeeeTech-A10M-Yelon-FrankensteinBuild/). |

## Stack

<img src="./assets/stack.svg" alt="Stack. Backend and data: TypeScript, Node.js, NestJS, Python, FastAPI, Django / DRF, PHP / Laravel, PostgreSQL, MySQL, MongoDB, Redis, Temporal.io. Platform and infra: Linux, Docker, Kubernetes, Terraform, Nginx, AWS, GCP, Azure, GitHub Actions, GitLab, Hetzner. Architecture and security: multi-tenant isolation, PostgreSQL RLS, Clean Architecture / DDD, TDD, OWASP ASVS, LDAP / AD, JWT, Semgrep. AI and automation: Claude / OpenAI / Gemini APIs, MCP, RAG / vector search, LangChain / LangGraph, LLM evals, Playwright, n8n, Whisper. Also: React, Next.js, Vue.js, C++, embedded / Klipper, Fusion 360." width="100%">

<details>
<summary>Stack as text</summary>

- **Backend & data:** TypeScript, Node.js, NestJS, Python, FastAPI, Django / DRF, PHP / Laravel, PostgreSQL, MySQL, MongoDB, Redis, Temporal.io
- **Platform & infra:** Linux, Docker, Kubernetes, Terraform, Nginx, AWS, GCP, Azure, GitHub Actions, GitLab, Hetzner
- **Architecture & security:** multi-tenant isolation, PostgreSQL RLS, Clean Architecture / DDD, TDD, OWASP ASVS, LDAP / AD, JWT, Semgrep
- **AI & automation:** Claude / OpenAI / Gemini APIs, MCP, RAG / vector search, LangChain / LangGraph, LLM evals, Playwright, n8n, Whisper
- **Also:** React, Next.js, Vue.js, C++, embedded / Klipper, Fusion 360

</details>

---

<sub>Jeleń is Polish for deer, and Yelon is roughly how it sounds in English. The banner and stack graphics are plain SVG files in this repo, generated by <code>scripts/gen.py</code>.</sub>
