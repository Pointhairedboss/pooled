# 32 · Large MoE expert residency and streaming

**Phase:** Research → design → implementation (gated)  
**Status:** Proposed  
**Reference workload:** Mistral Nano via chonk.cpp  
**Related:** 10 · Expert-split MoE; 31 · MoE split correctness; existing MoE/offload research.

## Rationale

Pooled already executes MoE models. The next question is whether it can support models whose complete expert weights exceed practical GPU memory. chonk.cpp's reported RTX 3090 run is a useful reference for GPU/host-memory cooperation, not a drop-in runtime or proof of WebGPU compatibility.

## Initial hypothesis

For batch-one decode, prefer expert residency local to each execution node, backed by host memory and local storage where practical. Do not assume remote expert dispatch is efficient: existing Pooled research indicates it may require communication at many MoE layers. Keep layer-range room distribution as the baseline.

## Plan

1. Reproduce and pin the reference run, model and quantisation.
2. Map Nano operators and tensor formats against Pooled's current loader and kernels.
3. Design minimal expert residency state, cache policy, exact miss handling and telemetry.
4. Prototype local cache/streaming and compare resident, LRU and predictive prefetch.
5. Integrate only through existing engine/room abstractions.
6. Evaluate remote expert transfer/compute separately for workloads where batching may amortise communication.

## Go/no-go gates

- No port decision until model/operator compatibility and the actual chonk.cpp memory pipeline are understood.
- No cache implementation without an exact, tested miss path.
- No remote expert strategy by default without a reproducible win over local residency.
- No performance claim without commit, hardware, model revision, context and generation settings.

## Success

A measured, correctness-preserving large-MoE residency path in Pooled, or a documented decision to target native peer or defer the work. Existing dense, MoE and room workloads must not regress.