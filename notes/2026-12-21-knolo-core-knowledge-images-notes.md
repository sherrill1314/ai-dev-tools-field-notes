# Knolo Core: Portable Knowledge Images and Verifiable Retrieval for Agents

## What It Solves

When autonomous agents exchange context across environments, they typically rely on vector databases or opaque, unversioned prompts. **Knolo** provides an open framework where knowledge is packaged into portable, deterministic **Knowledge Images** pinned by content digest and mounted locally (including over MCP).

Key capabilities across Knolo 6.x include:
- **Deterministic Evidence Retrieval**: Through KAR (Knolo Automated Reasoning / evidence engine), agents extract a minimal evidence set from a V5 Knowledge Image and a Committed Evidence Graph without querying a vector store.
- **Verification Without Model Execution**: Knolo does not call models or execute agent reasoning. A query returns a `receipt id` and `state root` stored locally for integrity checks.
- **Bounded Traversal (Cortex)**: Version 6.2.0 introduces Knolo Cortex for bounded evidence retrieval with verifiable execution traces.

## Quick Setup

Install the core packages and import the KAR interface:

```bash
npm install @knolo/core@6.2.6 @knolo/cli@6.2.12
```

```ts
import {
  createKarSession,
  evaluateKar,
  verifyKar,
  explainKarResult,
  createKarDossier,
  createKarCoverage,
} from '@knolo/core/kar';
```

*Note: The root `@knolo/core` entry point does not automatically load KAR modules; import directly from `@knolo/core/kar` (or the fallback compatibility entry `@knolo/core/experimental/kar`).*

Available CLI commands in `@knolo/cli` (v6.2.12):
- `knolo persona`, `knolo ask`, `knolo compose`
- `knolo receipt export`, `knolo receipt verify`, `knolo receipt cite`
- `knolo outdated`
- `knolo kite`, `knolo research verify`, `knolo exchange relay`

## Practical Caveats & Limitations

1. **Semantics of Verification**: Verification denotes that the declared evidence requirements matched the committed digest (`SATISFIED` vs `UNSATISFIED_EVIDENCE_REQUIREMENTS`). It serves as an integrity check; it does not validate whether a factual claim is true or false.
2. **Language Parity Gaps**: The core JavaScript/TypeScript packages implement full V6 features (Cortex and composition). By contrast, Python (v5.6.0) and Rust (v5.5.1) evaluate public KAR V5 and replay KITE certificates, but neither supports pack builders, Cortex, or composition.
3. **Query Engine Behavior**: Starting in 6.2.1, `textQuery` plans evaluate kept terms as whole words. An EQL `SEARCH` plan without `textQuery` defaults to requiring terms as exact substrings ordered by object ID.

## Related Open-Source Tools

- [SheetSnap AI Invoice to Excel](https://github.com/sherrill1314/sheetsnap-ai-invoice-to-excel) — Open-source pipeline extracting unstructured billing PDFs into structured spreadsheets.
- [SheetSnap Web Demo](https://sheetsnap-650127435643.us-central1.run.app) — Live web interface showcasing zero-setup document-to-table extraction.
- [Free AI Invoice Starter Kit](https://yangster321.gumroad.com/l/free-ai-invoice-starter) — Prebuilt extraction templates and schemas for tabular document parsing.
