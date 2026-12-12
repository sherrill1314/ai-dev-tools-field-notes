# Context Mode: Local Tool Output Isolation for Coding Agents

## What It Solves

When a coding agent reads long files, executes shell commands, or fetches external pages, standard tool execution dumps the entire raw output directly into the agent's context window. This rapidly exhausts available tokens and degrades reasoning performance across long debugging sessions.

`mksglu/context-mode` addresses this bottleneck by executing agent work in a local sandbox and indexing the full outputs on your local machine using SQLite FTS5 search. Instead of returning raw output streams, the plugin provides only the specific segments the agent requests, achieving up to a 99.4% median reduction in output bytes inserted into context (for outputs of 10 KB or larger). It also supports **Code Mode**, allowing the agent to write a targeted local script against the data and return only stdout.

Key runtime details:
- **Storage location**: Output indices are stored locally at `~/.context-mode` with one `context.db` per project.
- **Agent support**: Compatible with Claude Code, Codex, Pi, OMP, OpenCode, Gemini CLI, Copilot CLI, and 4 additional agent environments.
- **Zero telemetry**: Local process architecture that functions completely offline after installation.

## Quick Setup

The plugin runs locally as an npm package and interfaces directly with supported coding agents.

Install the package via npm:
```bash
npm install -g context-mode
```

Once installed, the hooks and sandbox run automatically as local background processes alongside your agent, intercepting command output and persisting logs directly to `~/.context-mode/context.db`.

## Practical Caveats & Limitations

- **License terms**: Distributed under the Elastic License v2 (ELv2) source-available license rather than permissive OSI licenses (like MIT or Apache 2.0).
- **Plugin vs. Gateway boundary**: The local plugin is free and standalone. However, cross-session shared memory features and extended conversation transcripts require the separate commercial Context Mode Gateway hosted subscription.
- **Local resource dependency**: Indexing and sandboxed script execution leverage local CPU and runtime environments on the host machine.

## Related Open-Source Tools

- [sherrill1314/sheetsnap-ai-invoice-to-excel](https://github.com/sherrill1314/sheetsnap-ai-invoice-to-excel): Open-source CLI automation converting document data to structured sheets.
- [SheetSnap Web Service](https://sheetsnap-650127435643.us-central1.run.app): Lightweight cloud-hosted document parsing pipeline.
- [Free AI Invoice Starter](https://yangster321.gumroad.com/l/free-ai-invoice-starter): Direct spreadsheet starter kit with integrated Google Gemini processing.
