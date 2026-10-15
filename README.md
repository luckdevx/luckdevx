<div align="center">

# luckdevx

**Deterministic runtimes, token economics, and security sandboxes for autonomous AI agents.**

Building local-first developer infrastructure, AST manipulation pipelines, and zero-overhead sandboxes that keep autonomous coding agents fast, safe, and token-efficient.

[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white&style=flat-square)](#)
[![Node.js](https://img.shields.io/badge/Node.js-%E2%89%A520-339933?logo=node.js&logoColor=white&style=flat-square)](#)
[![Bun](https://img.shields.io/badge/Bun-000000?logo=bun&logoColor=white&style=flat-square)](#)
[![Model Context Protocol](https://img.shields.io/badge/MCP-Standard-6E56CF?logo=anthropic&logoColor=white&style=flat-square)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-0969da?style=flat-square)](#)

[🚀 Flagship Systems](#-flagship-systems) &nbsp;•&nbsp; 
[📦 Tools Matrix](#-tools--systems-matrix) &nbsp;•&nbsp; 
[🧠 Engineering Tenets](#-engineering-tenets) &nbsp;•&nbsp; 
[⚡ Telemetry & Activity](#-telemetry--activity) &nbsp;•&nbsp; 
[✉️ Contact](#-contact)

</div>

---

> Autonomous agents shouldn't be given blind `sudo` or unbounded context windows.
> I engineer the deterministic layer underneath: terminal firewalls that intercept destructive shell commands, AST skeletonizers that strip function bodies to save 60–80% of prompt tokens, local circuit breakers that survive `429 Too Many Requests`, and zero-knowledge vaults for local secrets. Everything runs locally, offline-first, without cloud vendor lock-in.

---

### 🚀 Flagship Systems

#### [opencode-antigravity](https://github.com/luckdevx/opencode-antigravity)
[![npm version](https://img.shields.io/npm/v/opencode-antigravity?logo=npm&color=cb3837&style=flat-square)](https://www.npmjs.com/package/opencode-antigravity)
[![CI Status](https://img.shields.io/github/actions/workflow/status/luckdevx/opencode-antigravity/ci.yml?logo=github&label=CI&style=flat-square)](https://github.com/luckdevx/opencode-antigravity/actions)
[![License](https://img.shields.io/github/license/luckdevx/opencode-antigravity?color=2ea44f&style=flat-square)](https://github.com/luckdevx/opencode-antigravity/blob/main/LICENSE)

Multi-account OAuth authentication provider and intelligent model routing plugin for OpenCode. Automates credential refresh, manages Google Antigravity quotas (Gemini 3.8 Flash, Gemini 3 Pro, Claude 4.6), supports thinking-model variants, and provides zero-downtime fallback failovers across distributed account pools.
```bash
npm i -g opencode-antigravity
```

#### [agent-jail](https://github.com/luckdevx/agent-jail)
[![npm version](https://img.shields.io/npm/v/agent-jail?logo=npm&color=cb3837&style=flat-square)](https://www.npmjs.com/package/agent-jail)
[![License](https://img.shields.io/github/license/luckdevx/agent-jail?color=2ea44f&style=flat-square)](https://github.com/luckdevx/agent-jail/blob/main/LICENSE)

Zero-overhead terminal firewall and blast-radius containment engine for autonomous coding agents. Evaluates shell commands against strict AST/pattern policies before execution, blocking destructive filesystem modifications (`rm -rf`, `mkfs`, raw partition writes), unauthorized network pipes (`curl ... | bash`), and unvetted git force pushes.
```bash
npx agent-jail -- bash -c "npm test"
```

#### [quota-guard](https://github.com/luckdevx/quota-guard)
[![npm version](https://img.shields.io/npm/v/quota-guard?logo=npm&color=cb3837&style=flat-square)](https://www.npmjs.com/package/quota-guard)
[![License](https://img.shields.io/github/license/luckdevx/quota-guard?color=2ea44f&style=flat-square)](https://github.com/luckdevx/quota-guard/blob/main/LICENSE)

Local HTTP reverse-proxy and circuit-breaker for LLM client tools and agent loops. Intercepts `429 Too Many Requests` and upstream rate-limits in real-time, streaming seamless failover traffic to backup models or local inference engines (Ollama, vLLM) without crashing multi-step agent runs.
```bash
npx quota-guard --upstream https://api.openai.com --fallback http://127.0.0.1:11434
```

#### [skill-lint](https://github.com/luckdevx/skill-lint) & [skillmaxx](https://github.com/luckdevx/skillmaxx)
[![npm version](https://img.shields.io/npm/v/skill-lint?logo=npm&color=cb3837&style=flat-square)](https://www.npmjs.com/package/skill-lint)
[![npm version](https://img.shields.io/npm/v/skillmaxx?logo=npm&color=cb3837&style=flat-square)](https://www.npmjs.com/package/skillmaxx)

Complete verification and discovery suite for Agent Skills (`SKILL.md`). **skill-lint** enforces schema rules, detects broken links, and calculates context overhead before agents burn tokens. **skillmaxx** deterministically discovers project topologies and provisions verified skills without hallucinated instructions.
```bash
npx skill-lint ./skills --strict
npx skillmaxx
```

---

### 📦 Tools & Systems Matrix

<details open>
<summary><b>🛡️ AI Agent Security & Runtime Infrastructure</b></summary>

| Tool | Status / Distribution | Description | Quick Execution |
| :--- | :--- | :--- | :--- |
| **[opencode-antigravity](https://github.com/luckdevx/opencode-antigravity)** | [![npm](https://img.shields.io/npm/v/opencode-antigravity?style=flat-square&color=cb3837)](https://www.npmjs.com/package/opencode-antigravity) | OAuth multi-account gateway & quota router for OpenCode | `npm i -g opencode-antigravity` |
| **[agent-jail](https://github.com/luckdevx/agent-jail)** | [![npm](https://img.shields.io/npm/v/agent-jail?style=flat-square&color=cb3837)](https://www.npmjs.com/package/agent-jail) | Terminal firewall & command sandbox against dangerous agent actions | `npx agent-jail -- <command>` |
| **[quota-guard](https://github.com/luckdevx/quota-guard)** | [![npm](https://img.shields.io/npm/v/quota-guard?style=flat-square&color=cb3837)](https://www.npmjs.com/package/quota-guard) | Local reverse proxy & circuit-breaker for HTTP 429 failovers | `npx quota-guard --upstream ...` |
| **[env-seal](https://github.com/luckdevx/env-seal)** | [![npm](https://img.shields.io/npm/v/env-seal?style=flat-square&color=cb3837)](https://www.npmjs.com/package/env-seal) | AES-256-GCM local `.env` vault & compile-time `process.env` typings | `npx env-seal --seal` |

</details>

<details open>
<summary><b>⚡ Token Economy, AST & Agent Protocols</b></summary>

| Tool | Status / Distribution | Description | Focus |
| :--- | :--- | :--- | :--- |
| **[context-trimmer](https://github.com/luckdevx/context-trimmer)** | `[TypeScript / AST]` | Code skeletonizer stripping function bodies to preserve 60–80% prompt tokens | AST Compiler API |
| **[skill-lint](https://github.com/luckdevx/skill-lint)** | [![npm](https://img.shields.io/npm/v/skill-lint?style=flat-square&color=cb3837)](https://www.npmjs.com/package/skill-lint) | Linter & token-budget estimator for agent capability specifications | AgentOps / SKILL.md |
| **[skillmaxx](https://github.com/luckdevx/skillmaxx)** | [![npm](https://img.shields.io/npm/v/skillmaxx?style=flat-square&color=cb3837)](https://www.npmjs.com/package/skillmaxx) | Topology discovery engine injecting agent instructions without hallucination | Project Topology |
| **[prompt-diff](https://github.com/luckdevx/prompt-diff)** | `[TypeScript / Diff]` | Semantic diff & prompt-smell regression detector (pleading, weak negations) | Prompt Engineering |
| **[mcp-git-chronicle](https://github.com/luckdevx/mcp-git-chronicle)** | `[TypeScript / MCP]` | Model Context Protocol server for Git archaeology, churn, & co-change coupling | MCP / Stdio |
| **[ts-deadcode](https://github.com/luckdevx/ts-deadcode)** | `[TypeScript / AST]` | Static import-graph analyzer detecting orphaned files & dead code | Static Analysis |

</details>

<details open>
<summary><b>🛠️ Local-First Developer Utilities & Zero-Dependency Tooling</b></summary>

| Tool | Status / Distribution | Description | Quick Execution |
| :--- | :--- | :--- | :--- |
| **[git-pulse](https://github.com/luckdevx/git-pulse)** | [![npm](https://img.shields.io/npm/v/git-pulse?style=flat-square&color=cb3837)](https://www.npmjs.com/package/git-pulse) | Zero-API, offline Git activity card & SVG generator | `npx git-pulse --days 90` |
| **[schema-craft](https://github.com/luckdevx/schema-craft)** | [![npm](https://img.shields.io/npm/v/schema-craft?style=flat-square&color=cb3837)](https://www.npmjs.com/package/schema-craft) | Instant JSON Schema & TypeScript `d.ts` generator from JSON / stdin | `curl ... \| npx schema-craft --ts` |
| **[fast-mock](https://github.com/luckdevx/fast-mock)** | [![npm](https://img.shields.io/npm/v/fast-mock?style=flat-square&color=cb3837)](https://www.npmjs.com/package/fast-mock) | Zero-config directory-based REST mock server with latency injection | `npx fast-mock --dir ./mocks` |
| **[http-replay](https://github.com/luckdevx/http-replay)** | [![npm](https://img.shields.io/npm/v/http-replay?style=flat-square&color=cb3837)](https://www.npmjs.com/package/http-replay) | Record upstream HTTP responses for deterministic offline CI replay | `npx http-replay --port 8080` |
| **[markdown-deck](https://github.com/luckdevx/markdown-deck)** | [![npm](https://img.shields.io/npm/v/markdown-deck?style=flat-square&color=cb3837)](https://www.npmjs.com/package/markdown-deck) | Single-file Markdown to offline interactive HTML slide deck presenter | `npx markdown-deck slides.md` |
| **[bench-diff](https://github.com/luckdevx/bench-diff)** | `[TypeScript / CLI]` | Micro-benchmark runner with median, p90, & terminal ASCII bar charts | Micro-benchmarking |
| **[sqlite-lens](https://github.com/luckdevx/sqlite-lens)** | `[TypeScript / SQLite]` | Zero-dependency terminal schema visualizer & index inspector | Terminal DB Inspector |

</details>

---

### 🧠 Engineering Tenets

1. **Determinism over prompt optimism** — Never ask an LLM to guess what can be extracted reliably via AST parsing, ripgrep, or filesystem checks. If code structure can be verified deterministically, keep it out of the prompt.
2. **Context windows are not garbage dumps** — Massive contexts increase hallucination drift and burn budget exponentially. Skeletonize code, prune orphaned branches, and enforce strict token budgets at compile time.
3. **Local-first state, zero blast radius** — Agent runtimes belong in local sandboxes (`~/.config`, SQLite, terminal firewalls), never blind sudo access or opaque cloud lock-in.
4. **Zero-dependency discipline** — Core developer utilities should install in milliseconds, run offline, and execute without fragile supply-chain bloat.

---

### 🛠️ Systems & Runtimes

- **Languages & Runtimes**: TypeScript, Node.js (>=20), Bun, Go, Rust
- **Agent Protocols & APIs**: Model Context Protocol (MCP), OpenCode Extensibility API, HTTP SSE Streaming, JSON-RPC 2.0
- **Security & Persistence**: AES-256-GCM, Scrypt, SQLite, Linux Process Isolation, JSON Schema

---

### ⚡ Telemetry & Activity

<!-- Self-hosted activity card generated via luckdevx's own tool: npx git-pulse -->
<div align="center">
  <img src="assets/pulse.svg" alt="luckdevx git-pulse activity card" />
  <br/><br/>
  <img height="150" src="https://github-readme-stats.vercel.app/api?username=luckdevx&show_icons=true&theme=github_dark&hide_border=true&count_private=true" alt="GitHub Stats" />
  <img height="150" src="https://github-readme-stats.vercel.app/api/top-langs/?username=luckdevx&layout=compact&theme=github_dark&hide_border=true" alt="Top Languages" />
</div>

---

### ✉️ Contact

- Found a tool useful? **Star the repository** — it directly drives open-source discoverability.
- Encountered a bug or want a new feature? **Open an issue** on the respective repository.
- Building autonomous AI agents or local developer runtimes? Connect on [GitHub](https://github.com/luckdevx).

<div align="center">
<sub>Crafted with local-first discipline · Deterministic tooling for autonomous agents</sub>
</div>
