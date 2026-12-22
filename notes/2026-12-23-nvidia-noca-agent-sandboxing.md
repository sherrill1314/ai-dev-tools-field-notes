# NVIDIA NOCA: Sandboxed Computer-Use Agent and CLI Architecture

## What It Solves

[NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) (NVIDIA Open Computer Agent) is an experimental research toolkit designed to test, benchmark, and constrain computer-use AI agents executing workflows across desktop interfaces, web browsers, and terminal shells.

Traditional computer-use frameworks often run agent logic directly on the machine where actions occur, making it difficult to enforce strict boundary controls or evaluate risk. NOCA separates the runtime into isolated components:
- **Target Machine Isolation**: Actions are executed inside an isolated target virtual machine via the target user's session.
- **Agent Sandboxing with OpenShell**: The Python agent runtime runs inside an [NVIDIA OpenShell](https://github.com/NVIDIA/OpenShell) sandbox that applies runtime controls over filesystem access and network calls.
- **Centralized Multi-VM CLI**: A Go-based CLI provisions and manages target VMs and sandboxes, orchestrates model request routing, and coordinates task execution across multiple desktop targets in parallel from a single terminal.
- **Auditability and Assessment**: Records step-by-step actions, tool approvals, intermediate state transitions, and execution outcomes for benchmarking against datasets like OSWorld, WebArena, MyPCBench, and WeaveBench.

## Quick Setup

The repository organizes tooling between a Go CLI and a Python agent implementation:

1. **Inspect Repository Layout**:
   - `CLI (Go)`: Responsible for launching VMs, managing sandboxes, routing inference requests, and monitoring parallel tasks.
   - `Agent (Python)`: Located under `agent/`, handles experimental planning, browser/desktop tool calls, and result verification inside an OpenShell sandbox.

2. **Review Documentation and Workflows**:
   - Refer to the official [CLI reference](docs/cli/README.md) for sandbox provisioning flags and task orchestration.
   - Review `agent/docs/README.md` for tool configuration and approval settings.
   - Access task templates in `examples/demos/README.md` for repeatable benchmarks.

## Practical Caveats & Limitations

- **Experimental Research Tooling**: NOCA is structured for security and evaluation research rather than plug-and-play desktop automation.
- **OpenShell Dependency**: Enforcing sandbox boundaries requires NVIDIA OpenShell runtime support on the host environment.
- **Architecture Bifurcation**: Operating the environment requires both Go (to build and invoke the CLI orchestrator) and Python (to run the core agent tools and evaluation harness).

## Related Open-Source Tools

- [SheetSnap](https://github.com/sherrill1314/sheetsnap-ai-invoice-to-excel): Local-first pipeline converting invoice documents and screenshots directly into clean Excel spreadsheets.
- [SheetSnap Web Demo](https://sheetsnap-650127435643.us-central1.run.app): Interactive web playground for structured invoice extraction and table reconciliation.
- [Free AI Invoice Starter Kit](https://yangster321.gumroad.com/l/free-ai-invoice-starter): Downloadable prompt templates, parser presets, and schema definitions for document processing workflows.
