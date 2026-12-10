# LangBot: Self-Hosted AI Agent Gateway Across IM and Chat Platforms

## What It Solves

Connecting LLM backends or agent pipelines to real-world chat platforms usually involves writing repetitive webhook glue, handling disparate payload schemas, and managing platform authentication manually. [LangBot](https://github.com/langbot-app/LangBot) acts as a unified bot layer and orchestration gateway across communication networks.

Key architectural capabilities confirmed in the release:
- **Cross-Platform IM Connectors**: Integrates natively with Discord, Slack, Telegram, WeChat (WeCom, Enterprise WeChat bots, and Official Accounts), Lark/飞书, DingTalk, QQ, LINE, and Matrix.
- **Direct Agent & Model Plugs**: Connects external orchestration engines like Dify, n8n, Langflow, and Coze, or runs directly against models including DeepSeek, ChatGPT (GPT), Claude, Gemini, GLM, Ollama, SiliconFlow, and Kimi.
- **Canvas & Workflow Automation**: Hosts visual workflows, knowledge base orchestration, timed reminders, alert forwarding, and extension marketplace add-ons.

## Quick Setup

### 1. One-Line CLI Install (`lbctl`)

For macOS or Linux environments:
```bash
curl -fsSL https://langbot.app/install.sh | bash
```

For Windows PowerShell:
```powershell
irm https://langbot.app/install.ps1 | iex
```

This automatically sets up Python dependencies or containers and provisions the `lbctl` CLI tool without requiring root privileges. Once finished, access the local control dashboard at `http://localhost:5300`.

To update later:
```bash
lbctl upgrade
```

### 2. Docker Compose Deployment

To manage the stack with Docker Compose:
```bash
git clone https://github.com/langbot-app/LangBot
cd LangBot/docker
docker compose --profile all up -d
```

## Practical Caveats & Limitations

- **Service Surface Area**: The repository exposes a substantial surface area (workflow canvas, debug chat, monitoring dashboard, and multiple IM adapters). Using `docker compose --profile all` spins up all modules simultaneously, which may require significant memory compared to running a single headless daemon.
- **Bot Credential Management**: While setup takes minimal steps (chat app selection, AI selection, test ping), individual chat platforms like WeCom, Lark, and DingTalk enforce strict enterprise callback verification, IP whitelists, and webhook signing rules that must be pre-configured on each platform portal.

## Related Open-Source Tools

- [sherrill1314/sheetsnap-ai-invoice-to-excel](https://github.com/sherrill1314/sheetsnap-ai-invoice-to-excel) — Serverless document extraction pipeline parsing receipts and invoices into structured Excel files.
- [SheetSnap Cloud Web Runner](https://sheetsnap-650127435643.us-central1.run.app) — Production Google Cloud Run deployment for batch OCR and tabular financial data transformations.
- [Free AI Invoice Starter Kit](https://yangster321.gumroad.com/l/free-ai-invoice-starter) — Minimal operational templates and schemas for automated financial document intake.
