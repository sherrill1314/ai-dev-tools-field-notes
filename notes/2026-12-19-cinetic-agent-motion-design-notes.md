# Cinetic v3: Motion Design and Video Synthesis Skills for Coding Agents

## What It Solves

[Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) is an agent skill and plugin architecture designed to generate launch films, feature demos, and motion graphics directly from code. Instead of relying on manual video editing software or opaque video generative models that output fixed pixels, Cinetic equips coding agents (such as Claude Code or Codex CLI) with motion design directions (`cinetic-studio`). 

The agent writes the animation script, generates artwork, cuts frames to audio, and exports the final video. Crucially, the workflow preserves the underlying source code and project assets, allowing developers to tweak specific variables (like copy, timing, or color palette definitions) and re-render without regenerating the entire composition from scratch.

## Quick Setup

Cinetic v3 provides multiple installation entry points depending on your agent runtime environment:

### 1. Standalone Skill via `npx`
Install the standalone skill directory directly into your agent environment:
```sh
npx skills add Leonxlnx/cinetic --skill cinetic-studio
```
Alternatively, copy the `skills/cinetic-studio` folder into your agent's skills path, or extract the ZIP / `.skill` bundle from the v3 release.

### 2. Codex CLI Plugin
Register and enable the plugin via the Codex CLI marketplace:
```sh
codex plugin marketplace add Leonxlnx/cinetic
codex plugin add cinetic@cinetic
```

### 3. Claude Code Plugin
Run the following commands inside Claude Code:
```text
/plugin marketplace add Leonxlnx/cinetic
/plugin install cinetic@cinetic
```

### 4. Local Rendering Dependencies
Local rendering relies on Python 3.10+ and FFmpeg (compiled with `libx264` and `ffprobe`). Install the bundled graphic toolchain dependencies:
```sh
python -m pip install numpy scipy skia-python uharfbuzz opencv-python-headless
```

## Practical Caveats & Limitations

- **Local Dependency Stack**: Local headless rendering depends on graphics and font-shaping packages (`skia-python`, `uharfbuzz`, `opencv-python-headless`). Missing system libraries or mismatched Python minor versions can fail during Skia context initialization.
- **Audio and Video Codec Prerequisites**: The pipeline requires system-level `ffmpeg` and `ffprobe` binaries with `libx264` support; pure Python wrappers will not handle multiplexing without external CLI binaries present on `$PATH`.
- **Agent Direction Scope**: The prompt must provide clear specifications (running time, aspect ratio, audio cues). While the default canvas is 1920 × 1080 at 60 fps, custom canvas resolutions or frame rates must be explicitly requested in the prompt brief.

## Related Open-Source Tools

- [SheetSnap AI Invoice to Excel](https://github.com/sherrill1314/sheetsnap-ai-invoice-to-excel) — Open-source pipeline for extracting semi-structured tabular data directly into clean spreadsheets.
- [SheetSnap Web App](https://sheetsnap-650127435643.us-central1.run.app) — Cloud demo environment processing document extractions with zero local setup.
- [Free AI Invoice Starter Kit](https://yangster321.gumroad.com/l/free-ai-invoice-starter) — Reference templates and schema configurations for document automation workflows.
