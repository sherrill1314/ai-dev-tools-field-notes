# Structuring Agentic Engineering Workflows with Claude Code Configuration

## What It Solves

Moving from ad-hoc terminal prompting ("vibe coding") to repeatable agent execution requires standardized file structures and explicit boundaries. `shanraisshan/claude-code-best-practice` curates file system conventions and configuration entry points for Claude Code tooling, laying out clear paths for subagents, automated commands, skills, orchestration workflows, hooks, and MCP servers.

Instead of managing sprawling instructions in session prompts, projects can compartmentalize agent instructions into predictable repository locations.

## Quick Setup

The repository details several core configuration files and directories under `.claude/` and the repo root:

1. **Subagents**: Place specialized persona definitions at `.claude/agents/<name>.md` to delineate role-specific instructions.
2. **Custom Commands**: Define reusable command triggers at `.claude/commands/<name>.md`.
3. **Skills**: Encapsulate reusable tool capabilities inside `.claude/skills/<name>/SKILL.md`.
4. **Lifecycle Hooks**: Attach custom execution triggers inside `.claude/hooks/`.
5. **MCP Servers**: Configure Model Context Protocol server connections using `.claude/settings.json` and `.mcp.json`.
6. **Workflows**: Script sequenced command executions, such as orchestration flows (e.g., `.claude/commands/weather-orchestrator.md`).

## Practical Caveats & Limitations

- **Strict Directory Layout**: Configuration paths are tightly coupled to the `.claude/` directory structure; deviation from expected locations (`.claude/agents/`, `.claude/skills/<name>/SKILL.md`) will prevent Claude Code from discovering assets.
- **MCP Configuration Scope**: MCP settings span both `.claude/settings.json` and repository-level `.mcp.json`. Care must be taken not to commit private server credentials or internal endpoint configurations to public version control.
- **Tool Maintenance**: Features like custom hooks and subagents require ongoing synchronization with official Anthropic skill schemas and runtime updates to avoid breakage across major Claude Code releases.

## Related Open-Source Tools

- [sherrill1314/sheetsnap-ai-invoice-to-excel](https://github.com/sherrill1314/sheetsnap-ai-invoice-to-excel) – Open-source document extraction and batch ingestion.
- [SheetSnap Web Application](https://sheetsnap-650127435643.us-central1.run.app) – Hosted web interface for automated receipt and document processing.
- [Free AI Invoice Starter](https://yangster321.gumroad.com/l/free-ai-invoice-starter) – Starter template for Google Sheets structured financial automation.
