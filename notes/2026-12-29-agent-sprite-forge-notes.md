# Agent Sprite Forge: Multi-Agent 2D Sprite and Browser Game Asset Workflows

## What It Solves

Generating coherent 2D game assets—characters, motion frames, attack animations, environments, and playable browser games—frequently stalls when working with single coding models that lack direct image synthesis capabilities. `0x0funky/agent-sprite-forge` structures agent skills and guide-based workflows across coding and multimodal models without requiring dedicated API keys beyond an existing consumer AI subscription.

The framework coordinates generation by delineating roles between director and painter models:
- **Standalone Generators:** Codex, Grok, or Antigravity can operate independently to direct and paint sprites or motion clips.
- **Orchestrated Setups:** Claude Code serves as the orchestration and direction engine while delegating rendering tasks to visual models (Codex for painting, or Grok for motion video clips).

## Quick Setup

Agent Sprite Forge operates through instructional skill guides compatible with Claude Code, Codex, Grok, and Antigravity. 

Supported agent configurations from verified benchmarks:
- **Codex (Solo):** Directs generation and paints sprite frames directly.
- **Grok (Solo):** Directs actions and leverages its video model to handle motion clips.
- **Claude Code + Codex:** Claude Code provides directional prompting and structure verification, while Codex produces the individual sprite frames.
- **Claude Code + Codex + Grok:** Grok outputs a motion reference clip, Codex renders each individual frame drawing, and Claude directs and inspects output.
- **Antigravity (Solo):** Directs and paints frames within tool image allowance limits.

Prompts can begin from short descriptions, such as specifying character archetypes, action sequences (e.g., flying side kicks), or environmental setups.

## Practical Caveats & Limitations

- **Generation Latency:** Generating complete multi-frame sequences is time-intensive. Measured benchmarks report single-action sprite generation (e.g., a kick and run) taking between 13 minutes (Codex solo, 6 pictures) up to 101 minutes (Claude Code + Codex, 12 pictures).
- **Model Feature Disparities:** Claude Code cannot paint natively; pairing with Codex, Grok, or Antigravity is mandatory when using Claude as the director.
- **Allowance Caps:** Single-agent workflows like Antigravity can hit platform picture quotas during asset generation before multi-frame sets finish.

## Related Open-Source Tools

- [sherrill1314/sheetsnap-ai-invoice-to-excel](https://github.com/sherrill1314/sheetsnap-ai-invoice-to-excel) – Deterministic extraction pipeline converting messy image and PDF invoices into clean Excel tables.
- [SheetSnap Live Web App](https://sheetsnap-650127435643.us-central1.run.app) – Hosted interface for testing document extraction without local toolchain configuration.
- [Free AI Invoice Starter Kit](https://yangster321.gumroad.com/l/free-ai-invoice-starter) – Reusable starter templates and extraction prompts for processing structured accounts payable data.
