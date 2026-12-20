# Epoch 03 — QA and acceptance gates

QA is independent of implementation. The QA agent reports pass/fail against explicit evidence; a successful build alone is not acceptance.

## Required gates

### G0 — Reference integrity
- chonk.cpp commit and model revision pinned.
- Model architecture, quantisation, licence and runtime prerequisites verified.
- RTX 3090 reproduction includes exact settings and memory profile, or a reproducible blocker report.
- Upstream claims are distinguished from independently reproduced measurements.

### G1 — Architecture and interface
- Existing Pooled loader, MoE engine, cache/storage, room runtime and native-peer roadmap inspected.
- Browser WebGPU versus native-peer decision documented.
- No duplicate MoE backend or parallel transport introduced without an approved decision.
- Cache miss and fallback semantics are specified before implementation.

### G2 — Correctness
- Exact routing and model semantics preserved.
- Tests cover resident hit, miss, eviction, concurrent/in-flight load, cancellation, interrupted load and memory pressure.
- Compare outputs against a trusted reference with documented tolerances.
- No silent top-k reduction, expert substitution or dropped work.

### G3 — Performance
- Cold and warm runs separated; prefill and decode reported separately.
- Report TTFT, prompt/decode throughput, p50/p95 latency and GPU/host/storage/network costs where relevant.
- Every result records commit, hardware, model revision, context and generation settings.
- Neutral and negative results are retained.

### G4 — Regression and integration
- Existing dense and MoE test suites pass.
- Existing room/split correctness tests pass.
- Solo and multi-node outputs are compared.
- No model is advertised as supported until its validated limits are documented.

### G5 — Distributed strategy
- Remote expert work is compared with local residency under measured RTT, bandwidth, loss and churn.
- Remote placement is not made default without a repeatable workload-specific advantage.

## Release decision

QA provides a signed-off report listing each gate, evidence, failures and accepted limitations. The technical lead cannot waive correctness failures silently; any exception requires a documented decision from the project owner.