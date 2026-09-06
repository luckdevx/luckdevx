# luckdevx

Software engineer building infrastructure, developer tooling, security runtimes, and developer ergonomics for autonomous AI agents and modern engineering teams. Focused on deterministic execution, token context economy, zero-knowledge security, and offline-first workflows.

---

### Featured Open Source Tooling & Systems

#### 🛡️ AI Agent Security & Ops
- **[agent-jail](https://github.com/luckdevx/agent-jail)** `[TypeScript / Security / Sandboxing]`
  Zero-overhead terminal firewall and dangerous command sandbox for autonomous coding agents. Enforces strict command pattern matching, flags blast-radius operations (`rm -rf`, `mkfs`, force git push, curl pipes to bash), and isolates risk.
  ```bash
  npx agent-jail -- bash -c "npm test"
  ```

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
  Local reverse proxy and circuit breaker for LLM client tools. Intercepts `429 Too Many Requests` in real-time, streaming uninterrupted failovers to backup models without breaking agent loops.
  ```bash
  npx quota-guard --upstream https://api.openai.com --fallback http://127.0.0.1:11434
  ```

- **[prompt-diff](https://github.com/luckdevx/prompt-diff)** `[TypeScript / Diff Engine / AgentOps]`
  Semantic diff engine and prompt smell regression detector for AI agent system prompts. Evaluates token drift, flags weak negations, pleading phrases, and prompt bloat before releasing updates.
  ```bash
  npx prompt-diff base_prompt.md pr_prompt.md
  ```

- **[mcp-git-chronicle](https://github.com/luckdevx/mcp-git-chronicle)** `[TypeScript / Model Context Protocol / Stdio]`
  Zero-dependency Model Context Protocol (MCP) server providing deep Git archaeology, churn hotspot detection, and co-change coupling analysis to AI coding agents (OpenCode, Cursor, Claude Code).
  ```bash
  npx mcp-git-chronicle
  ```

#### ⚡ Developer Tooling & Micro-Utilities
- **[env-seal](https://github.com/luckdevx/env-seal)** `[TypeScript / Cryptography / AES-256-GCM]`
  Zero-knowledge local `.env` vault & automatic TypeScript type generator. Ciphers secrets with scrypt key derivation and generates compile-time `process.env` definitions.
  ```bash
  npx env-seal --seal --pass "master-key"
  npx env-seal --types --out src/env.d.ts
  ```

- **[ts-deadcode](https://github.com/luckdevx/ts-deadcode)** `[TypeScript / Static Analysis / AST]`
  Zero-dependency static dead code and orphaned file detector for TypeScript & JavaScript codebases. Analyzes import graphs to identify forgotten files and clean up repository debt.
  ```bash
  npx ts-deadcode ./src
  ```

- **[schema-craft](https://github.com/luckdevx/schema-craft)** `[TypeScript / JSON Schema / CodeGen]`
  Instant JSON Schema and TypeScript `d.ts` declaration generator from raw JSON samples, files, or stdin pipes.
  ```bash
  curl -s https://api.github.com/users/luckdevx | npx schema-craft --ts
  ```

- **[fast-mock](https://github.com/luckdevx/fast-mock)** `[TypeScript / HTTP / Mock Server]`
  Zero-config directory-based HTTP REST mock server with automatic route parameters, artificial latency injection, and CORS headers.
  ```bash
  npx fast-mock --dir ./mocks --port 3000
  ```

- **[bench-diff](https://github.com/luckdevx/bench-diff)** `[TypeScript / Performance / CLI]`
  Micro-benchmark runner with statistical median, p90 calculations, and instant terminal ASCII bar charts.
  ```bash
  npx bench-diff benchmark.js --iterations 5000
  ```

- **[sqlite-lens](https://github.com/luckdevx/sqlite-lens)** `[TypeScript / SQLite / Database Visualizer]`
  Zero-dependency terminal schema visualizer, row counter, and index inspector for local SQLite databases.
  ```bash
  npx sqlite-lens app.db
  ```

- **[http-replay](https://github.com/luckdevx/http-replay)** `[TypeScript / HTTP Proxy / Testing]`
  Zero-dependency local HTTP reverse-proxy for recording upstream responses and deterministic offline replay for CI tests and isolated local development.
  ```bash
  npx http-replay --target https://api.github.com --port 8080
  ```

- **[markdown-deck](https://github.com/luckdevx/markdown-deck)** `[TypeScript / HTML5 / Presentation]`
  Zero-dependency Markdown to single-file, offline interactive HTML slide deck presenter with keyboard navigation and dark mode.
  ```bash
  npx markdown-deck slides.md
  ```

- **[git-pulse](https://github.com/luckdevx/git-pulse)** `[TypeScript / Git Plumbing / SVG]`
  Zero-API, offline Git activity card generator. Analyzes local commits, line churn, and hourly commit distribution to render dark-mode SVG vector cards directly for READMEs and profiles.
  ```bash
  npx git-pulse --days 90 --out pulse.svg
  ```

---

### Engineering Principles

1. **Determinism over prompt optimism** — Never ask an LLM to guess what can be extracted reliably via AST, ripgrep, or filesystem checks.
2. **Strict Context Budgeting** — Model context windows are not garbage dumps. Optimize prompts and schemas to minimize noise, prevent hallucination drift, and reduce token burn.
3. **Local-first state & Zero Bloat** — Tool configurations, session caches, and runtime metadata belong in isolated local runtimes (`~/.config`, SQLite) with minimal dependency graphs.

---

### Systems & Runtimes

- **Core**: TypeScript, Node.js, Bun, Rust, Go
- **Protocols & Runtimes**: Model Context Protocol (MCP), OpenCode Extensibility API, HTTP SSE Streaming, JSON-RPC 2.0
- **Persistence & Cryptography**: SQLite, AES-256-GCM, Scrypt, JSON Schema
- **Focus**: Multi-agent orchestration, CLI tooling, AST parsing, Circuit breakers, AgentOps
