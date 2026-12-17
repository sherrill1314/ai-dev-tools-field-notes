# Configuring Claude Code: Subagents, Commands, and Skills Architecture

## What It Solves

Ad-hoc prompt engineering inside terminal assistants often fails to scale across complex repositories. The `shanraisshan/claude-code-best-practice` repository curates concrete patterns for shifting from informal prompting to structured agentic workflows in Claude Code. It codifies project-level configurations into distinct architectural primitives:

- **Subagents**: Specialized task handlers defined in markdown files under `.claude/agents/<name>.md`.
- **Commands**: Custom workflow triggers configured via `.claude/commands/<name>.md`.
- **Skills**: Modular domain capabilities organized inside `.claude/skills/<name>/SKILL.md`.
- **Workflows & Hooks**: Multi-step orchestration scripts (such as orchestrator commands) and runtime hooks located in `.claude/hooks/`.
- **MCP Integration**: Declarative server definitions placed inside `.claude/settings.json` and `.mcp.json`.

## Quick Setup

To apply these configuration patterns to a project using Claude Code, structure your repository layout around the `.claude/` directory and root MCP manifests:

```text
.
├── .claude/
│   ├── agents/
│   │   └── reviewer.md
│   ├── commands/
│   │   └── weather-orchestrator.md
│   ├── skills/
│   │   └── data-analysis/
│   │       └── SKILL.md
│   ├── hooks/
│   └── settings.json
└── .mcp.json
```

Configure your integrations as follows:

1. Define custom subagents by adding `.claude/agents/<name>.md` for dedicated sub-tasks.
2. Expose project commands by adding markdown instructions to `.claude/commands/<name>.md`.
3. Bundle self-contained skills inside `.claude/skills/<name>/SKILL.md`.
4. Connect external services through standard Model Context Protocol servers in `.mcp.json` or `.claude/settings.json`.

## Practical Caveats & Limitations

- **File-Based Structure**: The system expects strict directory naming conventions (`.claude/agents/`, `.claude/commands/`, `.claude/skills/`). Misplaced files or incorrect extensions will prevent Claude Code from recognizing capabilities.
- **Scope Management**: While skills and subagents provide modularity, managing overlapping instructions across multiple `.claude/` markdown files requires explicit boundaries to prevent conflicting directives during command runs.
- **MCP Protocol Dependencies**: MCP servers configured via `.mcp.json` or `.claude/settings.json` depend on external server processes being reachable in the local environment.

## Related Open-Source Tools

- [SheetSnap AI Invoice to Excel](https://github.com/sherrill1314/sheetsnap-ai-invoice-to-excel) — Open-source automation pipeline parsing tabular data into spreadsheets.
- [SheetSnap Web Demo](https://sheetsnap-650127435643.us-central1.run.app) — Cloud runtime instance for testing document extraction workflows.
- [Free AI Invoice Starter Kit](https://yangster321.gumroad.com/l/free-ai-invoice-starter) — Starter templates and prompts for automated invoice processing.
