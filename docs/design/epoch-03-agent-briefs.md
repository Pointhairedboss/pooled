# Epoch 03 — Agent briefs

Read first: docs/agents.md, docs/architecture.md, docs/research/moe-2026-09.md, docs/research/offload-2026-09.md, roadmap/10-moe-expert-split.md, roadmap/31-moe-split-correctness.md and docs/design/epoch-03-large-moe-expert-residency.md.

## Team model

One technical lead owns architecture and integration. Specialist agents own bounded investigations. Begin with Agents 0, 1 and 5. Agents 2–4 may implement only after the design/interface gate. QA remains independent.

### Agent 0 — Technical lead / Pooled architect
Map existing loader, MoE kernels, cache/storage, room runtime and native-peer work. Reconcile the earlier expert-split roadmap with measured offload research. Own interfaces, decision log, integration plan and scope. Do not assume CUDA portability or introduce a parallel runtime. Acceptance: every agent works to one reviewed design and existing capabilities are reused.

### Agent 1 — Reference runtime and model researcher
Pin chonk.cpp and model revisions; verify architecture, expert count/top-k, tensor inventory, quantisation and licence. Reproduce the RTX 3090 result or document blockers. Record VRAM, host RAM, storage/page-cache use, PCIe behaviour, TTFT and throughput. Separate independently reproduced results from upstream claims. Do not port code. Acceptance: another engineer can reproduce the run and explain its memory/transfer pipeline.

### Agent 2 — Engine and model-format integration
Trace GGUF parsing, tensor types, dequantisation, uploads and current MoE operators. Compare Nano's graph and tensors against Pooled. Identify WebGPU constraints and whether native peer is required. Propose only minimal missing support after approval. Do not fork chonk.cpp into the browser runtime or alter routing semantics. Acceptance: compatibility demonstrated at tensor/operator level with tests.

### Agent 3 — Expert residency, cache and storage
Inventory existing weight-cache and OPFS facilities. Define expert identity, tiers, admission, eviction, in-flight deduplication, memory pressure and exact miss recovery. Measure warm/cold storage and upload paths. Compare resident, LRU and prefetch policies. Do not treat remote memory as local RAM or silently discard misses. Acceptance: bounded, observable and tested residency behaviour.

### Agent 4 — Prefetch and distributed evaluation
Build on existing router-lookahead research. Measure prefetch recall, wasted bytes, lead time and stall reduction. Compare local spill, remote fetch and remote compute across realistic network conditions. Separate batch-one decode from batched prefill and concurrent sessions. Do not assume expert-parallel decode is beneficial. Acceptance: a measured policy and reproducible cost comparison.

### Agent 5 — Independent QA / performance auditor
Review assumptions and test plans before implementation. Independently verify output equivalence, cache hit/miss/eviction, interrupted loads, memory pressure, solo and room execution, and benchmark reproducibility. Challenge unsupported throughput claims and check existing regression suites. Do not validate your own implementation. Acceptance: written pass/fail report against the epoch gates.

## Handoff contract

Each agent reports: findings and evidence; files inspected/changed; tests and exact commands; benchmark configuration; known limitations; unresolved decisions; recommended next step. Shared interfaces and cross-agent changes go through Agent 0.