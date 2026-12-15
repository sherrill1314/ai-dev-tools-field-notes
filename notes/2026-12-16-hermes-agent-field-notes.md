# NousResearch/hermes-agent: Terminal UI, Multi-Platform Gateway, and Self-Improving Agent Runtime

## What It Solves

Most agent harnesses tie execution loops directly to the local developer workstation and suffer from context degradation across long-horizon workflows. `hermes-agent` by Nous Research introduces an autonomous runtime featuring an integrated memory loop, persistent skill creation, and multi-backend remote execution.

Key architectural capabilities explicitly detailed in the documentation include:
- **Closed Learning Loop & Memory**: Persists skills derived from complex tasks, allows skills to improve during usage (compatible with `agentskills.io`), triggers agent-curated memory nudges, and performs SQLite FTS5 session search paired with LLM summarization alongside Honcho dialectic user modeling.
- **Multi-Platform Gateway**: Interacts via a single gateway process spanning CLI, Telegram, Discord, Slack, WhatsApp, and Signal, including voice memo transcription and cross-platform continuity.
- **Terminal Interface (TUI)**: Offers multiline editing, slash-command autocomplete, interrupt-and-redirect control, and real-time streaming tool outputs.
- **Flexible Execution Backends**: Supports 6 built-in runtime backends (local, Docker, SSH, Modal, Daytona, Vercel Sandbox) and container plugins like Singularity/Apptainer. Serverless backends like Modal and Daytona hibernate when idle to minimize costs.
- **Subagent Delegation & Model Switching**: Supports isolated subagent spawning with customizable provider/routing limits, tool calling via RPC through Python scripts to collapse multi-step turns, and model switching via `hermes model` without code changes (Nous Portal, OpenRouter, OpenAI, or custom endpoints).

## Quick Setup

### Linux, macOS, WSL2

```bash
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
```

### Switching Models

Switch endpoints and model providers dynamically with no lock-in or codebase modification:

```bash
hermes model
```

### Native Windows

Native Windows is supported without mandatory WSL installation for CLI, gateway, TUI, and tools.

## Practical Caveats & Limitations

- **Backend Provisioning Dependencies**: Running remote sandboxes (Modal, Daytona, Vercel Sandbox, or remote SSH/Docker) requires external credential provisioning and configured network egress from your host.
- **Subagent Configuration Management**: While subagent providers and limits can be configured in Desktop under `Settings → Model → Subagents`, users must explicitly apply the complete routing rule to ensure downstream workers execute correctly.
- **Multi-Platform Gateway Operational State**: Running multiple messaging platforms (Telegram, Discord, Slack, WhatsApp, Signal) concurrently relies on a single continuous gateway daemon process.

## Related Open-Source Tools

- [sheetsnap-ai-invoice-to-excel](https://github.com/sherrill1314/sheetsnap-ai-invoice-to-excel) — MIT-licensed structured document extraction and conversion utility.
- [SheetSnap Cloud App](https://sheetsnap-650127435643.us-central1.run.app) — Web portal for receipt and document processing.
- [Free AI Invoice Starter](https://yangster321.gumroad.com/l/free-ai-invoice-starter) — Starter automation template for structured record tracking.
