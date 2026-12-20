# Epoch 03 — Large MoE expert residency and Mistral Nano

**Status:** Proposed; research and design gate first  
**Reference workload:** Mistral Nano using chonk.cpp  
**Related work:** Roadmap 10 (expert-split MoE), Roadmap 31 (MoE split correctness), existing MoE and offload research.

## Objective

Extend Pooled's existing MoE execution so models whose expert weights exceed practical GPU memory can be evaluated and, if viable, run through deliberate expert residency, streaming and prefetch.

This is not a greenfield MoE backend. Pooled already has MoE routing and kernels, a GGUF loader, layer-range room distribution, caching and research into expert offload. The task is to establish what is actually missing for a large MoE workload and implement only that gap.

## Architectural constraints

- Pooled's current primary execution path is browser WebGPU; chonk.cpp is a separate C++/CUDA runtime. CUDA code is not a drop-in WebGPU backend.
- Existing room distribution is based on contiguous layer ranges. Preserve that as the baseline.
- Existing offload research warns that dispatching experts across peers can introduce network crossings at many MoE layers. For batch-one decode, local expert residency with local storage spill is the initial hypothesis; remote expert execution must earn its place through measurement.
- Preserve exact routing and outputs by default. No silent top-k reduction, predicted-expert substitution or dropped cache misses.
- Keep downstream projects such as Cellular OS out of Pooled's implementation dependencies.

## Work packages

### WP0 — Reference reproduction
Pin the chonk.cpp commit and model revision. Verify model architecture, tensor inventory, quantisation, licence and runtime requirements. Reproduce the RTX 3090 result or record the exact blocker. Capture VRAM, host RAM, storage use, TTFT, prompt throughput, decode throughput and benchmark settings.

### WP1 — Architecture fit
Trace Pooled's existing model loader, MoE engine/kernels, weight cache, OPFS/storage path, room planner/transport and native-peer roadmap. Compare Nano's operators and tensor formats with existing support. Recommend browser WebGPU, native peer, reference-only adapter or no-go.

### WP2 — Expert residency design
Specify model/expert identity, storage tiers, residency states, admission and eviction, in-flight load deduplication, cancellation, memory pressure, cache-miss handling and telemetry. Reuse existing abstractions where possible.

### WP3 — Local prototype
Only after design approval, prototype exact local residency and streaming. Compare fully resident, reactive LRU and predictive-prefetch policies. Test cold/warm storage, eviction, interrupted loads and memory pressure. A miss must load the correct expert or take an explicit tested fallback/replay path.

### WP4 — Pooled integration and distributed evaluation
Integrate through current engine and room interfaces. Initially retain layer-range distribution and give each node local residency. Compare remote fetch/compute separately under realistic LAN and Wi-Fi conditions, including latency, bandwidth, loss and node churn.

## Milestones and gates

1. **M0: Reconnaissance.** Reproducible chonk.cpp report and architecture-fit matrix. No implementation architecture approved before this.
2. **M1: Design.** Approved minimal interface, correctness-preserving miss path and telemetry.
3. **M2: Local proof of concept.** Exact output checks and repeatable cold/warm benchmarks.
4. **M3: Pooled integration.** Existing dense, MoE and room tests remain green.
5. **M4: Distributed experiments.** Remote expert strategy becomes a product path only if measured results beat local residency for a defined workload.

## Required measurements

Record TTFT, prompt tokens/s, decode tokens/s, p50/p95 token latency, GPU/host memory, storage read latency, cache hit/miss rate, prefetch recall and wasted bytes, upload/transfer time, network bytes and output equivalence. Every claim must include hardware, model revision, commit and full settings in docs/bench-log.md.

## Non-goals

No rewrite of the WebGPU engine or networking; no general cluster scheduler; no distributed training; no assumed CUDA portability; no lossy routing shortcuts; no new model-picker entry before validation.

## Definition of done

Pooled has either a reviewed, tested path for large-MoE expert residency or a well-evidenced decision that the capability belongs in the native-peer roadmap or is not currently viable. A Nano demo is useful; the reusable outcome is a general, correctness-preserving expert-residency capability.