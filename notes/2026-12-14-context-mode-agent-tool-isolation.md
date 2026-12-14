# Context Mode Field Notes: Offloading Tool Output to Local SQLite

## What It Solves

When autonomous coding agents run shell commands, parse logs, or inspect large codebases, verbose tool output quickly floods the LLM context window. This blows through token limits, degrades instruction following, and increases API costs.

`context-mode` addresses this by acting as a local buffer plugin across coding agents (including Claude Code, Codex, Pi, OMP, OpenCode, Gemini CLI, and Copilot CLI):

- **Sandboxed Execution & Local Indexing:** Runs agent tasks inside a local sandbox and pipes the raw output into a local SQLite database (`~/.context-mode/<project>/context.db`) powered by FTS5 full-text search.
- **Context Trimming:** Instead of forwarding megabytes of raw CLI output or build transcripts, it supplies only targeted slices requested by the agent (benchmarked at a median 99.4% reduction on outputs >= 10 KB).
- **Code Mode:** Prompts the agent to run compact filtering scripts against outputs rather than ingesting entire blobs directly.
- **Zero Telemetry & Local Execution:** Operates entirely on the local machine after installation without sending usage metrics over external networks.

## Quick Setup

The plugin distributes via npm and hooks directly into supported coding agent runtimes.

1. Install via npm:
```bash
npm install context-mode
```

2. Database initialization:
Upon running tasks with supported agents, the plugin automatically creates and manages local SQLite storage in your home directory:
```bash
ls -la ~/.context-mode
# Structure: ~/.context-mode/<project-dir>/context.db
```

3. Offline Operation:
After downloading dependencies, execution, search, and sandboxing run fully offline using local SQLite and system binaries.

## Practical Caveats & Limitations

- **Local Process Overhead:** The sandbox and search index run as local child processes alongside your agent, requiring local disk write access and available CPU cycles for SQLite FTS5 updates.
- **Split Ecosystem (Plugin vs. Gateway):** The core local plugin is free under the ELv2 source-available license with zero telemetry. However, features like cross-session shared memory or transcript synchronization across devices belong to the hosted, proprietary "Context Mode Gateway" service.
- **Agent Integration Scope:** While it supports 11 coding agents and 9 MCP tools, setup ergonomics vary depending on whether the host agent supports native plugin hooks or relies on shell intercept wrappers.

## Related Open-Source Tools

- [sheetsnap-ai-invoice-to-excel](https://github.com/sherrill1314/sheetsnap-ai-invoice-to-excel) — Open-source automation pipeline converting structured invoice files into clean spreadsheets.
- [SheetSnap Cloud Web App](https://sheetsnap-650127435643.us-central1.run.app) — Web-hosted document processing tool running zero-retention extraction pipelines.
- [Free AI Invoice Starter Template](https://yangster321.gumroad.com/l/free-ai-invoice-starter) — Minimal starter kit for parsing incoming accounting records with AI workflows.
