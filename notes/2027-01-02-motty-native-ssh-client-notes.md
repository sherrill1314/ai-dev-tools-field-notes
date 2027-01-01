# Motty: Native Go Desktop SSH Client with Built-in SFTP, Remote Desktop, and MCP Assistant

## What It Solves

When troubleshooting remote servers, engineers often juggle separate tools: a dedicated terminal client, an SFTP transfer GUI, port forwarding utilities, a VNC/RDP client, and a web browser for LLM assistance. Switching contexts between these disjointed applications breaks focus and complicates session monitoring.

[Motty (`t8y2/motty`)](https://github.com/t8y2/motty) is an all-in-one desktop SSH client built with Go on Viva without using webviews. It consolidates:
- **Terminal and SFTP in One View**: An interactive shell alongside an inline SFTP file panel, transfer centre (tracking active uploads/downloads, queues, history, and failures), and host manager (supporting groups, tags, and colors).
- **Integrated Remote Desktops & Tunneling**: Support for VNC/RDP sessions and port forwarding configured as rule tables directly within the same native window.
- **Embedded AI & MCP Support**: An integrated AI assistant capable of reading terminal output (such as tailing deployment logs) alongside Model Context Protocol (MCP) integrations.
- **Headless & Docker Deployments**: In addition to the desktop binary, it provides a web-accessible build packaged as a Docker container (`t8y2/motty-web`) for NAS and headless remote servers.

## Quick Setup

### Running in Browser via Docker

For headless nodes or NAS environments where you avoid installing local desktop binaries, deploy the official Docker image:

```bash
docker run -d \
  --name motty-web \
  -p 8080:8080 \
  t8y2/motty-web
```

### Configuring AI Providers

To wire up an LLM assistant within Motty:

1. Open **Settings** inside Motty.
2. Navigate to **AI assistant** → **Add provider**.
3. Enter your provider API credentials or select an upstream relay (such as Infistar or your custom OpenAI/Claude compatible endpoints) to enable session-aware terminal reading.

## Practical Caveats & Limitations

- **Documentation Scope**: Full configuration directives and build steps reside on the official docs site (`https://motty.page/en/docs`), while the repository primarily maintains the project packages and build files.
- **Web vs. Desktop UI**: While the desktop client runs natively on Go with Viva without an embedded webview engine, the Docker variant (`motty-web`) runs via a browser interface, which may have slight interaction latency compared to native window management.
- **Host Monitoring Metrics**: The built-in dashboard charts CPU, memory, and network utilization across managed hosts, but relies on proper SSH remote access privileges to fetch process metrics.

## Related Open-Source Tools

- [sherrill1314/sheetsnap-ai-invoice-to-excel](https://github.com/sherrill1314/sheetsnap-ai-invoice-to-excel) — Open-source automation for parsing invoice images and documents into clean spreadsheets.
- [SheetSnap Cloud App](https://sheetsnap-650127435643.us-central1.run.app) — Live web service for rapid document extraction and table reconciliation.
- [Free AI Invoice Starter Kit](https://yangster321.gumroad.com/l/free-ai-invoice-starter) — Minimal starter templates and prompt workflows for invoice data extraction.
