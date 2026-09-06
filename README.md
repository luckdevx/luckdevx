# luckdevx

Software engineer building infrastructure, developer tooling, and local-first runtimes for autonomous AI agents. Focused on deterministic execution, token context economy, and quota-resilient model routing.

---

### Featured Open Source Tooling

- **[skill-lint](https://github.com/luckdevx/skill-lint)** `[TypeScript / CLI / AST]`
  Zero-dependency linter and token-budget estimator for AI agent specifications (`SKILL.md`). Enforces imperative frontmatter rules, detects broken local file links, and calculates context overhead before agents burn tokens.
  ```bash
  npx skill-lint ./skills --strict
  ```

- **[context-trimmer](https://github.com/luckdevx/context-trimmer)** `[TypeScript / AST Compiler API]`
  High-performance code skeletonizer for coding agents. Parses TypeScript, JavaScript, and Python into ASTs and strips function bodies while preserving types, signatures, and docstrings — saving 60–80% of prompt tokens.
  ```bash
  npx context-trimmer ./src --stats
  ```

- **[quota-guard](https://github.com/luckdevx/quota-guard)** `[TypeScript / HTTP Proxy / Circuit Breaker]`
  Local, zero-latency reverse proxy and circuit breaker for LLM client tools. Intercepts `429 Too Many Requests` in real-time, streaming uninterrupted failovers to local engines (Ollama/vLLM) without breaking agent loops.
  ```bash
  npx quota-guard --upstream https://api.openai.com --fallback http://127.0.0.1:11434
  ```

- **[mcp-git-chronicle](https://github.com/luckdevx/mcp-git-chronicle)** `[TypeScript / Model Context Protocol / Stdio]`
  Zero-dependency Model Context Protocol (MCP) server providing deep Git archaeology, churn hotspot detection, and co-change coupling analysis to AI coding agents (OpenCode, Cursor, Claude Code).
  ```bash
  npx mcp-git-chronicle
  ```

- **[prompt-diff](https://github.com/luckdevx/prompt-diff)** `[TypeScript / Diff Engine / AgentOps]`
  Semantic diff engine and prompt smell regression detector for AI agent system prompts. Evaluates token drift, flags weak negations, pleading phrases, and prompt bloat before releasing prompt updates.
  ```bash
  npx prompt-diff base_prompt.md pr_prompt.md
  ```

- **[git-pulse](https://github.com/luckdevx/git-pulse)** `[TypeScript / Git Plumbing / SVG]`
  Zero-API, offline Git activity card generator. Analyzes local commits, line churn, and hourly commit distribution to render dark-mode SVG vector cards directly for READMEs and profiles with zero network dependencies.
  ```bash
  npx git-pulse --days 90 --out pulse.svg
  ```

- **[opencode-antigravity](https://github.com/luckdevx/opencode-antigravity)** `[TypeScript / OpenCode Extension]`
  Auth provider and multi-account gateway integration for OpenCode. Automates credentials refresh, session persistence, and multi-model fallback routines across distributed provider quotas.

- **[skillmaxx](https://github.com/luckdevx/skillmaxx)** `[TypeScript / CLI / Project Inspection]`
  Deterministic skill discovery engine for coding agents. Inspects project topology and injects scoped agent instructions with zero hallucinated configurations.

---

### Engineering Principles

1. **Determinism over prompt optimism** — Never ask an LLM to guess what can be extracted reliably via AST, ripgrep, or filesystem checks.
2. **Strict Context Budgeting** — Model context windows are not garbage dumps. Optimize prompts and schemas to minimize noise, prevent hallucination drift, and reduce token burn.
3. **Local-first state** — Tool configurations, session caches, and runtime metadata belong in isolated local runtimes (`~/.config`, SQLite) — never locked behind opaque cloud services.

---

### Systems & Runtimes

- **Core**: TypeScript, Node.js, Bun, Rust, Go
- **Protocols & Runtimes**: Model Context Protocol (MCP), OpenCode Extensibility API, HTTP SSE Streaming, JSON-RPC 2.0
- **Persistence & State**: SQLite, Local IPC, JSON Schema
- **Focus**: Multi-agent orchestration, CLI tooling, AST parsing, Circuit breakers, AgentOps
