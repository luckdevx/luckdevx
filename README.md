# luckdevx

Software engineer building infrastructure, developer tooling, and local-first runtimes for autonomous AI agents. Focused on deterministic execution, token context economy, and quota-resilient model routing.

---

### Featured Projects

- **[skill-lint](https://github.com/luckdevx/skill-lint)** `[TypeScript / CLI / AST]`
  Zero-dependency linter and token-budget estimator for agent skills (`SKILL.md`). Enforces imperative frontmatter rules, detects broken local file links, and calculates context overhead before agents burn tokens.
  ```bash
  npx skill-lint ./skills --strict
  ```

- **[opencode-antigravity](https://github.com/luckdevx/opencode-antigravity)** `[TypeScript / Node.js / OpenCode Extension]`
  Auth provider and multi-account gateway integration for OpenCode. Automates credentials refresh, session persistence, and multi-model fallback routines across distributed provider quotas.
  ```bash
  npm i -g opencode-antigravity
  ```

- **[skillmaxx](https://github.com/luckdevx/skillmaxx)** `[TypeScript / CLI / Project Inspection]`
  Deterministic skill discovery engine for coding agents. Inspects project topology and injects scoped agent instructions with zero hallucinated configurations.
  ```bash
  npx skillmaxx
  ```

- **[quota-guard](https://github.com/luckdevx/quota-guard)** `[Node.js / HTTP Proxy / Circuit Breaker]`
  Local, zero-latency reverse proxy and circuit breaker for LLM client tools. Intercepts `429 Too Many Requests` and quotas exhaustion in real-time, streaming uninterrupted failovers to local models (Ollama/vLLM) without breaking agent loops.

---

### Engineering Principles

1. **Determinism over prompt optimism** — Never ask an LLM to guess what can be extracted reliably via AST, ripgrep, or filesystem checks.
2. **Strict Context Budgeting** — Model context windows are not garbage dumps. Optimize prompts and schemas to minimize noise, prevent hallucination drift, and reduce token burn.
3. **Local-first state** — Tool configurations, session caches, and runtime metadata belong in isolated local runtimes (`~/.config`, SQLite) — never locked behind opaque cloud services.

---

### Systems & Runtimes

- **Core**: TypeScript, Node.js, Bun, Rust, Go
- **Protocols & Runtimes**: Model Context Protocol (MCP), OpenCode Extensibility API, HTTP SSE Streaming
- **Persistence & State**: SQLite, Local IPC, JSON Schema
- **Focus**: Multi-agent orchestration, CLI tooling, AST parsing, Circuit breakers
