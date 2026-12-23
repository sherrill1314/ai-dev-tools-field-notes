# DeepSeek 3FS: Disaggregated Storage Architecture for AI Training and Inference

## What It Solves

Modern large-scale AI workloads place extreme pressure on I/O infrastructure across data preparation, distributed training dataloaders, bursty checkpointing, and inference KVCache offloading. Traditional storage approaches often force compute nodes to handle local caching, dataset pre-shuffling, or complex custom storage APIs.

DeepSeek's Fire-Flyer File System (`3FS`) addresses these bottlenecks by implementing a disaggregated, high-performance distributed storage layer backed by modern SSDs and RDMA networks:

- **Disaggregated Throughput & Network Pooling**: Combines aggregate capacity across thousands of NVMe SSDs and hundreds of storage nodes, enabling locality-oblivious data access across compute clusters.
- **Strong Consistency via CRAQ**: Implements Chain Replication with Apportioned Queries (CRAQ), simplifying application logic around distributed writes and concurrent reads.
- **Stateless Metadata on Transactional Key-Value Stores**: Decouples metadata services (e.g., backed by FoundationDB) from storage chunks, exposing standard hierarchical file interfaces alongside specialized high-throughput APIs.
- **Pluggable Access Interfaces**: Provides standard FUSE mounts, USRBIO (user-space ring-based I/O), native client libraries, blob key-value clients, and a dedicated chunk-level KVCache client SDK.

## Quick Setup

3FS provides containerized environments and specialized client packages for benchmarking and integration.

### 1. Explore Containerized Environments and Tools

The repository provides Docker configurations and administrative utilities under `docker/` and CLI tool directories:

- Container execution entrypoints: `docker/README.md`
- Administrative inspection and utilities: `hf3fs_utils/README.md` and `src/client/trash_cli/README.md`
- Cluster data layout schemes: `deploy/data_placement/README.md`
- Web management interface: `src/client/hf3fs-webui/README.md`

### 2. Client SDKs and Interface Layers

Depending on throughput and integration requirements, workloads interface with 3FS through dedicated clients documented in `src/`:

- **Native Filesystem Client**: `src/client/fs/README.md`
- **Python USRBIO & FUSE Bindings**: `src/lib/py/README.md`
- **Dedicated KVCache Client SDK**: `src/client/kvcache/lib/README.md` (accesses the chunk API directly on `vnext` rather than mounting files)
- **Blob KV Client**: `src/client/blob_kv/README.md`
- **Chunk Engine**: `src/storage/chunk_engine/README.md`

### 3. Benchmarking Storage Bandwidth

To run storage throughput benchmarks with `fio` using user-space ring-based I/O, consult the USRBIO fio engine configuration located in `benchmarks/fio_usrbio/README.md`.

## Practical Caveats & Limitations

- **Hardware Assumptions**: Production benchmark metrics rely on high-spec storage hardware (such as PCIe 5.0 SSDs, RDMA NICs, and high-memory storage heads). Replicating peak read/write throughput requires matching network fabrics and RDMA enablement.
- **Branch Differentiation (`vnext` vs `main`)**: Erasure coding (EC) support and the dedicated chunk-level KVCache client SDK are introduced in the `vnext` branch; earlier iterations relied on standard file-based KVCache storage.
- **Transactional Metadata Dependency**: Metadata scaling depends on an underlying transactional key-value store (such as FoundationDB), which must be deployed, monitored, and operated as part of the storage topology.

## Related Open-Source Tools

- [sherrill1314/sheetsnap-ai-invoice-to-excel](https://github.com/sherrill1314/sheetsnap-ai-invoice-to-excel) — Extract receipt and invoice images into clean spreadsheet rows.
- [SheetSnap Live App](https://sheetsnap-650127435643.us-central1.run.app) — Cloud Run deployment for parsing receipt documents without manual entry.
- [Free AI Invoice Starter Kit](https://yangster321.gumroad.com/l/free-ai-invoice-starter) — Starter templates and prompt pipelines for invoice extraction.
