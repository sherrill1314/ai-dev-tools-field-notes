# Agent Sprite Forge: Layered 2D Asset Pipeline for Coding Agents

## What It Solves

Building 2D games typically requires coordinating distinct artistic and technical pipelines: character concepting, sprite sheet animation, environment layout, depth mapping, and engine assembly. `0x0funky/agent-sprite-forge` provides agent skills designed for tools like Claude Code, Codex, Grok, and Antigravity to convert structured text requests into production-ready 2D game components—including character moves, maps, layered environments, and browser-playable prototypes.

Rather than treating asset generation as a monolithic text-to-image step, the repository outlines a multi-pass, layered architecture:

- **Multi-Model Specialization**: Agents split tasks by capability—for example, Claude directs composition and scene logic, Codex handles rendering and painting, and Grok generates video-assisted reference clips for motion and move sequences.
- **Multi-Layer Scene Breakdown**: Fights and backgrounds are deconstructed into distinct planes (e.g., backdrop, ground, structures, foliage, lighting elements, bosses, companions, heroines, and visual effects) rather than baked flats, allowing game engines to recompose and animate elements independently.
- **Depth and Relief Passes**: Flat paintings are transformed into lighting-ready assets by generating corresponding grey depth maps and colored relief maps, enabling dynamic camera zoom and realistic scene illumination.

## Quick Setup

The project runs on top of standard coding agent runtimes without requiring standalone API keys for asset generation:

- **Prerequisites**: A single supported AI subscription (Claude Code, Codex, Grok, or Antigravity).
- **Execution Mode**: Skills configure your coding agent to scaffold assets, write scene scripts, and compile browser-compatible game views.
- **Browser-Only Path**: A no-setup web interface is also maintained by the authors for developers who prefer prompting characters and animations directly without local CLI configuration.

## Practical Caveats & Limitations

- **Demo Asset Licensing**: Reference games showcased in the repository (such as *HUNDRED BONES*) are separate creative works; their underlying game code and artwork are proprietary and excluded from the repository's open-source license.
- **Multi-Agent Coordination Overhead**: Chaining distinct models (directing with Claude, painting with Codex, referencing with Grok) requires managing asset boundaries and prompt handoffs manually unless wrapped into standardized agent skills.
- **Layer Alignment**: Generating complex 11-layer scenes requires precise framing and asset separation; downstream game engines must handle parallax scripts and layer sorting to prevent visual clipping.

## Related Open-Source Tools

- [SheetSnap GitHub](https://github.com/sherrill1314/sheetsnap-ai-invoice-to-excel) – Streamline and export tabular data from invoice images into clean Excel spreadsheets.
- [SheetSnap Web Demo](https://sheetsnap-650127435643.us-central1.run.app) – Browser-based utility for rapid document parsing and spreadsheet extraction.
- [Free AI Invoice Starter](https://yangster321.gumroad.com/l/free-ai-invoice-starter) – Reusable templates and prompts for building document processing agent workflows.
