# Epoch 03 — Agent working rules and escalation

## Principle

Agents work autonomously inside their assigned ownership. They do not make unilateral architectural decisions. Stop affected work and escalate when evidence suggests the approved design is wrong or shared contracts must change.

## Stop and escalate when

- Existing Pooled architecture materially differs from the epoch assumptions.
- A shared interface or another agent's subsystem must change.
- A new dependency, runtime or transport is proposed.
- Memory, correctness or performance assumptions fail.
- Network costs undermine the proposed strategy.
- A security, data-integrity or licence concern appears.
- Scope expands beyond the assigned deliverable.

Unrelated work may continue if it does not depend on the unresolved issue.

## Escalation report

Include:
1. Problem and where it was discovered.
2. Evidence: code, tests, measurements or authoritative documentation.
3. Impact: blocked work and affected components.
4. Options considered, including doing nothing.
5. Recommended option and rationale.
6. Exact decision or approval required.

## Decision authority

| Decision | Authority |
|---|---|
| Internal implementation within ownership | Assigned agent |
| Local refactor within ownership | Assigned agent |
| Shared interface changes | Technical lead |
| Architecture or execution-target changes | Technical lead; project owner for material scope/trade-offs |
| Cross-agent dependencies | Technical lead |
| Acceptance criteria changes | Project owner with QA input |
| Security or licence risk | Stop affected work; escalate to project owner |

Material decisions must be recorded in the epoch decision log.

## Prohibited workarounds

Do not silently bypass Pooled interfaces, duplicate existing functionality, change shared contracts without review, disable failing tests, conceal regressions or claim completion while acceptance criteria remain unmet. Temporary workarounds must be documented with an owner and removal condition.

## Conflict resolution

Agents present evidence and competing options. The technical lead decides within the approved scope and records the rationale. Changes to project objectives, major performance/correctness trade-offs or scope require the project owner's decision.

## Completion discipline

Declare work complete only when deliverables exist, tests and benchmark commands are recorded, limitations are documented, interfaces match the approved contract and changes are ready for independent review.

**Rule:** stop for a well-evidenced architectural decision rather than spend days implementing the wrong design. Autonomy in implementation; coherence in architecture.