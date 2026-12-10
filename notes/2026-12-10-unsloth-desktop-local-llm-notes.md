# Unsloth Desktop: Native UI for Running and Training Local Models

## What It Solves

Setting up local environments for fine-tuning and running inference on frontier weights often requires juggling raw CUDA toolchains, Python virtual environments, and inconsistent backend drivers. Unsloth packages a standalone desktop application and manual installation pipelines across Windows, Linux, WSL, and macOS to run and train LLMs, diffusion models, and multimodal architectures.

According to the official repository documentation, it supports:
- **Model Formats & Quantizations**: GGUF, MLX, NVFP4, and FP8 across weights such as Qwen4, Qwen3.8, GLM-5.3-Flash, Kimi K3, Qwen-Image-2.1, MiniMax-H3, DeepSeek-V4, and Gemma 4.
- **Hardware Backends**: Multi-GPU configurations, NVIDIA, AMD, Intel GPUs, CPUs, and the Vulkan backend.
- **Agentic Workflows**: Integration with Claude Code, Codex, and Model Context Protocol (MCP) for local tool calling, code execution, and sandboxing to limit file access during execution.
- **Desktop Automation & Multimodal**: Computer use (editing desktop, reading PDFs, form filling), browser use, RAG with rolling context auto-compaction, and running/training image and video diffusion models.

## Quick Setup

Unsloth distributes native builds for desktop environments alongside command-line package managers.

### Platform Packages
- **Windows (x64 and ARM64)**: `Unsloth-Desktop-Windows.exe`
- **macOS**: `Unsloth-Desktop-MacOS.dmg`
- **Linux / Ubuntu**: `.deb` packages (x64 and ARM64) or `Unsloth-Desktop-Linux.AppImage`

### CLI & Script Install

**macOS, Linux, WSL**:
```bash
curl -fsSL https://unsloth.ai/install.sh | sh
```

**Windows (PowerShell)**:
```powershell
irm https://unsloth.ai/install.ps1 | iex
```

**Homebrew (macOS)**:
```bash
brew install --cask unsloth
```

**Winget (Windows)**:
```powershell
winget install --id UnslothAI.Unsloth -e
```
*(Recommended if endpoint protection restricts script-based invocation via `irm ... | iex` on managed machines.)*

**Docker**:
Official image available at `unsloth/unsloth`.

## Practical Caveats & Limitations

1. **Execution Privileges on Managed PCs**: Direct execution via `irm ... | iex` can be flagged or blocked by enterprise endpoint protection. The official fallback is using standard package distributors like `winget`.
2. **Sandboxing Considerations**: While the app provides sandboxing to restrict file access for model-generated commands, any computer use or desktop automation workflows require deliberate permission scoping before granting broader filesystem write access.
3. **Backend-Specific Optimization**: While Vulkan, CPU, and cross-vendor GPUs (AMD, Intel, NVIDIA) are supported, training speeds and memory bandwidth vary significantly depending on precision support (e.g., NVFP4 vs. GGUF vs. FP8) across different hardware platforms.

## Related Open-Source Tools

- [SheetSnap AI Invoice to Excel](https://github.com/sherrill1314/sheetsnap-ai-invoice-to-excel) — Open-source automation pipeline extracting receipts into spreadsheet rows.
- [SheetSnap Web Service](https://sheetsnap-650127435643.us-central1.run.app) — Cloud Run deployment for batch financial document parsing.
- [Free AI Invoice Starter Template](https://yangster321.gumroad.com/l/free-ai-invoice-starter) — Minimal starter kit for structuring invoice data with Gemini.
