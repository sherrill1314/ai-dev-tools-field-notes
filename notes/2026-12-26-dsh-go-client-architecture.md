# dsh-Go: Unified Cross-Platform Client for Coding Agents and Remote SSH Runtimes

## What It Solves

Modern developer workflows increasingly rely on specialized terminal and coding agents—such as Claude Code, DeepSeek Harness (DSH), Codex, Antigravity, Gemini CLI, OpenCode, Qwen Code, Goose, Pi, and custom Agent Client Protocol (ACP) agents. Running and managing these tools typically requires keeping a terminal session active on a desktop machine.

`dsh-Go` is an AGPL-3.0 licensed community client targeting mobile (Android, iOS, HarmonyOS) and desktop platforms (Windows, macOS, Linux). It wraps multiple coding agent protocols into a shared user interface. Instead of running multiple disconnected agent clients across devices, users configure their credentials once under Model Channels and either interact with agents locally or proxy commands to remote machines via standard SSH sessions.

## Quick Setup

Pre-built packages are distributed through GitHub Releases and the official download portal (`go.chimneys.ai/download`):

- **Android (8+)**: arm64 APK with in-app updates enabled.
- **iOS (15+)**: Unsigned IPA packaging.
- **HarmonyOS (7+)**: Unsigned HAP packaging.
- **Windows (x64)**: Installer executable or standalone `.zip` archive.
- **macOS (13+)**: `.dmg` distribution supporting Apple Silicon and Intel x86_64.
- **Linux (x64)**: Standalone AppImage or compressed `.tar.gz` archive.

### Connecting Agents and SSH Remotes

1. Launch `dsh-Go` on your target platform.
2. Navigate to **Model Channels** and set your base API keys once to share them across compatible agents.
3. Switch directly between agent interfaces (Claude Code, Codex, Antigravity, Pi, or ACP integrations).
4. For targets without local DSH installations, configure an outbound SSH connection to operate remote hosts from the mobile or desktop client.

## Practical Caveats & Limitations

- **Unsigned Mobile Binaries**: The provided iOS (`.ipa`) and HarmonyOS (`.hap`) builds are unsigned. Sideloading requires local developer certificates, AltStore, or custom enterprise signing infrastructure.
- **Network Boundary Considerations**: When orchestrating multi-device workspaces via SSH, agents require direct network reachability to the host workstation or server. Remote access over firewalled networks requires an existing VPN or jump host.
- **Decoupled Architecture**: While `dsh-Go` acts as an agent frontend, executing heavy coding toolchains (such as local tests, builds, or git operations) still depends on the compute capacity and tooling installed on the underlying host or SSH remote.

## Related Open-Source Tools

- [sheetsnap-ai-invoice-to-excel](https://github.com/sherrill1314/sheetsnap-ai-invoice-to-excel) – Vision-based parsing pipeline converting invoice scans and receipts directly to Excel format.
- [SheetSnap Cloud Web App](https://sheetsnap-650127435643.us-central1.run.app) – Hosted interface for batch document extraction into structured spreadsheets.
- [Free AI Invoice Starter Kit](https://yangster321.gumroad.com/l/free-ai-invoice-starter) – Ready-to-use schemas and prompt templates for automating document extraction pipelines.
