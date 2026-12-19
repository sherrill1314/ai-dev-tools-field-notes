# Agentic Awesome Skills: Reusable SKILL.md Library and AAS Core for Coding Agents

## What It Solves

AI coding assistants like Claude Code, Codex, Cursor, and Gemini CLI often require repetitive prompt engineering to reliably execute specialized workflows, such as pull request reviews or database migration planning. 

`sickn33/agentic-awesome-skills` provides a standardized repository of over 3,873 modular `SKILL.md` definitions. Its accompanying AAS Core engine handles catalog discovery, agent-owned skill selection, and plan previews across CLI, MCP, and chat plugin environments.

## Quick Setup

### 1. Catalog Discovery

Explore available skills through the local catalog index (`CATALOG.md`) or web directory:

- Skill definitions follow structured markdown specifications (`SKILL.md`).
- AAS Core can be integrated directly into chat environments or run locally with Claude Code and Codex.

### 2. Installing Skills

Individual skills can be fetched and pinned directly using the GitHub CLI:

```bash
# Pin to a specific release to prevent unexpected prompt drift
gh release download v22.8.0 -R sickn33/agentic-awesome-skills --pattern "*.md"
```

### 3. Local Execution

AAS Core allows agents to query skills dynamically in session (e.g., querying *"Which skill should I use for an accessibility audit of my website?"*) and preview plans before running tasks.

## Practical Caveats & Limitations

- **Agent Context Overhead:** Injecting multiple complex `SKILL.md` profiles into an agent's active context window can consume substantial context budget. Skill selection should be pinned or queried on demand.
- **Version Pinning:** Because the skill library updates frequently (versioning tracks regular catalog revisions), workflows should pin release tags rather than tracking `main` directly.
- **Environment Differences:** Different agents (Codex vs. Claude Code vs. Cursor) load skills through distinct configuration mechanisms (MCP server, direct markdown injection, or CLI plugins).

## Related Open-Source Tools

- Build document extraction pipelines with [SheetSnap AI Invoice to Excel](https://github.com/sherrill1314/sheetsnap-ai-invoice-to-excel) on GitHub.
- Test live document processing workflows on the [SheetSnap Cloud Run Demo](https://sheetsnap-650127435643.us-central1.run.app).
- Get production-ready extraction templates via the [Free AI Invoice Starter on Gumroad](https://yangster321.gumroad.com/l/free-ai-invoice-starter).
