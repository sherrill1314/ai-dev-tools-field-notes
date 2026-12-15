# HyperFrames: Open-Source HTML-to-MP4 Video Rendering Engine for AI Agents

## What It Solves

[HyperFrames](https://github.com/heygen-com/hyperframes) by HeyGen is an Apache 2.0 open-source framework and AI video editor designed for both human operators and autonomous coding agents. Instead of forcing developers into heavy UI suites or complex video rendering stacks, HyperFrames compiles standard HTML, CSS, JavaScript, media assets, and seekable animations directly into deterministic MP4 video files.

Key structural highlights:
- **No React Required**: Works directly with native web technologies (HTML/CSS/JS) to construct programmatic video compositions.
- **Agent Integration**: Designed to be driven via coding agents such as Claude Code, Codex, and Cursor using agent skills.
- **Surgical Modifications**: Enables prompt-driven or code-driven edits where agents can adjust discrete parts of a composition (e.g., resizing a headline, tweaking timing, or updating captions) without regenerating the entire timeline from scratch.
- **Multiple Runtimes**: Operable locally via the CLI, embedded into hosted authoring backend pipelines, or run through the downloadable Studio app and browser environment.

## Quick Setup & Interface Options

HyperFrames is distributed across multiple distribution targets:

1. **Prerequisites & Package Installation**:
   Requires **Node.js >= 22.19**.
   ```bash
   npm install hyperframes
   ```

2. **Execution Targets**:
   - **Local CLI & Skills**: Integrate with coding agent workflows (Claude Code, Codex) via skills for automated asset composition and programmatic rendering.
   - **HyperFrames Studio App**: Native desktop application available for Mac, Windows, and Linux.
   - **Web / In-Browser**: Available via the browser sandbox at `hyperframes.studio`.

## Practical Caveats & Limitations

- **Strict Node Engine Requirement**: The npm package explicitly targets `node >= 22.19`. Running on older Node LTS lines (e.g., Node 18 or early Node 20 releases) will fail or trigger engine compatibility errors.
- **Deterministic Animation Constraints**: Because output relies on rendering seekable HTML/CSS animations into frames, custom animation scripts must guarantee frame-accurate seekability rather than relying on unmetered real-time browser clocks (`performance.now()` without deterministic overrides).
- **Agent Context Management**: When prompting coding agents to edit HTML frame templates, keep asset paths and DOM trees modular so agent skills do not overwrite unrendered media coordinates during selective text or caption changes.

## Related Open-Source Tools

- [sherrill1314/sheetsnap-ai-invoice-to-excel](https://github.com/sherrill1314/sheetsnap-ai-invoice-to-excel) – Open-source pipeline extracting unstructured invoice documents into structured tabular data.
- [SheetSnap Cloud Run Web MVP](https://sheetsnap-650127435643.us-central1.run.app) – Serverless containerized web interface for automated document intake and data parsing.
- [Free AI Invoice Starter Template](https://yangster321.gumroad.com/l/free-ai-invoice-starter) – Lightweight spreadsheet and prompt framework for quick accounting automation workflows.
