# Thysrael/Horizon: AI-Powered Daily News Radar and Briefing Engine

## What It Solves

[Thysrael/Horizon](https://github.com/Thysrael/Horizon) functions as a personalized, automated news radar designed to filter noise and deliver daily curated briefings in both English and Chinese. Instead of requiring manual monitoring across fragmented RSS and news portals, it coordinates LLMs (including Claude, GPT, and Gemini models) to aggregate, process, and summarize updates automatically.

According to its repository badges and metadata, the project is powered by Python package manager [`uv`](https://github.com/astral-sh/uv) and integrates automated publication workflows (such as GitHub Actions running `deploy-docs.yml` targeting GitHub Pages documentation).

## Quick Setup

Horizon leverages Astral's `uv` tool for fast dependency management and execution. Ensure you have `uv` installed locally:

```bash
# Install uv if not already present
curl -LsSf https://astral.sh/uv/install.sh | sh

# Clone the repository
git clone https://github.com/Thysrael/Horizon.git
cd Horizon
```

Model provider support highlighted by the project includes:
- **Anthropic Claude**
- **OpenAI GPT**
- **Google Gemini**

Configure your environment variables with valid API keys for your preferred LLM provider before running the aggregation pipeline.

## Practical Caveats & Limitations

- **Model Provider Dependency**: Since briefing generation relies on third-party model APIs (Claude, GPT, or Gemini), generation latency, context limits, and token usage costs scale with source volume.
- **Automated Deployments**: As reflected in the repository's `deploy-docs.yml` workflow, static deployments and automated runs depend on GitHub Actions runners and GitHub Pages hosting.
- **Source Contribution**: The project explicitly accepts community sources and PRs, meaning source schemas and scraping reliability will vary across external feeds.

## Related Open-Source Tools

- [sherrill1314/sheetsnap-ai-invoice-to-excel](https://github.com/sherrill1314/sheetsnap-ai-invoice-to-excel): Parse unstructured receipts and invoice scans into structured Excel formats using vision models.
- [SheetSnap Web Application](https://sheetsnap-650127435643.us-central1.run.app): Production cloud interface for automated ledger transformations and data extraction.
- [Free AI Invoice Starter Kit](https://yangster321.gumroad.com/l/free-ai-invoice-starter): Self-hosted templates and prompts for running document-to-spreadsheet pipelines.
