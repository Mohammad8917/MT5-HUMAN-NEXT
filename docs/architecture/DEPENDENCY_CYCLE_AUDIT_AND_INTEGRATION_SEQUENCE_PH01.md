# MT5-HUMAN-NEXT — Dependency-Cycle Audit and Workstream Integration Sequence

**Status:** PH-01 architecture review — conditional design; no merge or implementation authorization  
**Date:** 2026-12-16  
**Working branch:** `docs/live-baseline-and-python-policy-20261216`  
**Repository:** `Mohammad8917/MT5-HUMAN-NEXT`  
**Baseline reviewed:** dependency edge matrix commit `539d01713badf4d84e89a9ab362c86ce0361ae7f`  
**Governing decisions:** ADR-PH01-001 through ADR-PH01-006 and the PH-01 Dependency Edge Authorization Matrix.

> This record evaluates the declared dependency model and the observed Git branch state. It does not claim that a source-code import graph exists or that runtime behavior has been tested. It grants no permission to merge branches, modify `main`, create packages, or begin feature implementation.

## 1. Review scope and evidence boundary

This audit checks:

1. Whether the declared consumer-to-provider edges form a directed acyclic graph at the architecture-model level.
2. Whether a reverse edge, callback, shared mutable state, persistence adapter, composition root, event channel, or test seam could conceal a cycle.
3. Whether ownership and contract boundaries are sufficient to prevent reach-through.
4. Whether the ten Git workstreams have independent development history and are ready for integration.
5. A safe, dependency-aware integration sequence, including the split responsibilities of Engineering and Validation.

**Evidence limitation:** a graph described in documents is not the same as the import graph of executable source code. The repository currently has no approved package/import mapping and no feature implementation tree from which a real static dependency graph can be computed. Therefore the result below is a design-level audit only.

## 2. Observed Git state

The following values were read from GitHub during this review:

| Ref | Observed HEAD |
|---|---|
| `main` | `50dc5c8967558825b053ae87227566aec0aeb16b` |
| `development` | `b540987df9456c90ce67d9980f252d338f0a8126` |
| `docs/engineering-constitution-2026` | `539d01713badf4d84e89a9ab362c86ce0361ae7f` |
| All ten `feature/*` branches | `b540987df9456c90ce67d9980f252d338f0a8126` |

The ten feature refs currently resolve to the same commit:

- feature/vision: b540987df9456c90ce67d9980f252d338f0a8126
- feature/intelligence: b540987df9456c90ce67d9980f252d338f0a8126
- feature/mt5-interaction: b540987df9456c90ce67d9980f252d338f0a8126
- feature/mt5-tools: b540987df9456c90ce67d9980f252d338f0a8126
- feature/chart-engine: b540987df9456c90ce67d9980f252d338f0a8126
- feature/data-storage: b540987df9456c90ce67d9980f252d338f0a8126
- feature/engineering: b540987df9456c90ce67d9980f252d338f0a8126
- feature/validation: b540987df9456c90ce67d9980f252d338f0a8126
- feature/windows-platform: b540987df9456c90ce67d9980f252d338f0a8126
- feature/android-platform: b540987df9456c90ce67d9980f252d338f0a8126

The recursive tree at `b540987df9456c90ce67d9980f252d338f0a8126` was complete (`truncated=false`) and contained only the initial repository governance/documentation entries: README, constitution gate, constitution and project overview asset. It contained no feature source/package tree.

GitHub comparison evidence:

- `development` versus `main`: 18 commits ahead, 0 behind. The compare response lists governance/documentation files, not feature source files.
- `docs/engineering-constitution-2026` versus `main`: 48 commits ahead, 0 behind. This is a documentation workstream, not a feature implementation branch.
- Pull request listing returned no PRs in the repository at the time of this check.

**Snapshot validity:** The commit and ahead/behind values in the table above are historical values from the original review. PH-00 section 1.1 preserves the pre-amendment tree snapshot at documentation-branch HEAD `777822044a1f38bba9f37b462ec83456eb33f48e`. The current post-amendment live-ref revalidation is recorded below. This design audit does not authorize changing the integration base or merging any branch.

### 2.1 Live-ref revalidation before this audit-file amendment — 2026-12-16

The following refs and comparisons were re-read from GitHub at working-branch HEAD `97b2187dedfcdaa49102cf66b494a93ae3046280`, immediately before this audit-file update. This is a point-in-time snapshot; this commit itself advances the working branch and does not change the observed `main`, `development`, documentation or feature refs:

| Ref | Current HEAD | Comparison evidence |
|---|---|---|
| `main` | `50dc5c8967558825b053ae87227566aec0aeb16b` | Baseline; unchanged |
| `development` | `b540987df9456c90ce67d9980f252d338f0a8126` | 18 commits ahead of main; 0 behind |
| `docs/engineering-constitution-2026` | `777822044a1f38bba9f37b462ec83456eb33f48e` | 78 commits ahead of development; 96 ahead of main; 0 behind both |
| `docs/live-baseline-and-python-policy-20261216` | `97b2187dedfcdaa49102cf66b494a93ae3046280` | 6 commits ahead of documentation branch; 84 ahead of development; 102 ahead of main; 0 behind each |
| `docs/python-policy-reconciliation-20261216` | `e3515bf86a3bd6bf4c24194bf57033f34e631111` | 4 commits ahead of development; 22 ahead of main; 0 behind both |

The repository currently lists 15 branches. All ten `feature/*` refs still point to the exact `development` HEAD; no independent feature commits are present. The pull-request collection returned 0, Actions runs returned `total_count=0`, and rulesets returned an empty list. Branch listing reports `protected=false` for all 15 refs; the active integration cannot read full `main` branch-protection settings (HTTP 403), so administrative protection remains BLOCKED for verification.

**Interpretation:** the ten feature branches exist as refs, but they do not yet have distinct branch histories or demonstrated feature work. They are reserved at a common starting point; this is not itself a defect before work is authorized. Do not call them independently developed, integrated, tested, or merge-ready. Do not merge the shared initial commit ten times. The documentation branch is a direct descendant of `development` (78 ahead, 0 behind), not a diverged history; its integration still requires an explicit approved PR/review plan. The current amendment branch is six commits ahead of that documentation branch and has not been merged.

## 3. Declared dependency graph — topological review

The authorized edges in the dependency matrix describe these production dependencies:

- Vision consumes Windows Platform capture/identity contracts.
- Chart Engine consumes Vision observations and Windows display-geometry metadata.
- Intelligence consumes Vision observations and Chart Engine context.
- MT5 Tools consumes Intelligence results and Chart Engine context/geometry.
- MT5 Interaction consumes MT5 Tools proposals, Chart Engine freshness/geometry, Vision post-action observations and Windows narrow capabilities.
- Data Storage implements domain-owned repository ports.
- Engineering composition wires selected application services and concrete adapters.
- Validation consumes public contracts and supported test seams only.
- Android is future-only and depends only on a future approved application-facing contract.

A valid topological layering of the current production graph is:

```text
Layer 0 — Windows Platform public capability contracts
           |
Layer 1 — Vision
           |
Layer 2 — Chart Engine
           |
Layer 3 — Intelligence
           |
Layer 4 — MT5 Tools
           |
Layer 5 — MT5 Interaction

Cross-cutting, not a domain predecessor:
  Data Storage adapters — implement domain-owned repository ports
  Engineering composition — wires approved services and adapters
  Validation — independently verifies public contracts at every layer
  Android Platform — future-only; outside current-release graph
```

This is a dependency layering, not a mandatory chronological schedule for every task. For example, Validation can prepare contract tests before a provider is implemented, and Data Storage can develop adapter mechanics once the relevant domain-owned ports are stable.

### 3.1 Design-level cycle result

<badge color="success">No cycle identified in the declared candidate graph</badge>

The listed production edges admit the topological order above. No declared domain edge requires a provider to import its consumer. This result is limited to the explicit edge register; it does not prove that unrecorded callbacks, imports or runtime channels are absent.

### 3.2 Cycle and hidden-channel threat register

| Threat ID | Potential cycle / hidden coupling | Required invariant | Verification |
|---|---|---|---|
| CYC-001 | Vision imports Intelligence to obtain a chart decision while Intelligence already consumes Vision observations. | Vision publishes observations only; it never consumes downstream analysis. | Import deny test and contract-level test. |
| CYC-002 | Chart Engine calls OCR vendor internals or Vision private code while Vision consumes Windows capture. | Chart Engine consumes published observation contracts, not OCR implementation. | Public-import allowlist and private-module deny tests. |
| CYC-003 | Intelligence calls MT5 Tools to ask which tool should be selected, while MT5 Tools already consumes Intelligence results. | Intelligence remains descriptive and does not depend on tool selection. | Import graph test and behavior tests proving no tool/UI side effects. |
| CYC-004 | MT5 Tools injects input or calls Interaction to execute its own proposal. | Tools produces a proposal; Interaction alone owns authorization and execution orchestration. | Deny direct input imports; authorization-path tests. |
| CYC-005 | Interaction and Windows Platform call each other through callbacks or hidden event handlers. | Interaction consumes narrow platform ports; Windows Platform does not call domain policy or workflow code. | Adapter conformance tests, callback inventory and runtime dependency audit. |
| CYC-006 | Storage calls domain services to determine what to persist, while domains call Storage internals. | Domain owns semantic repository port; Storage implements adapter; composition wires it. | Import-direction tests and adapter conformance tests. |
| CYC-007 | Engineering becomes a service locator imported by domains, while composition also imports domain services. | Composition is the outermost wiring boundary; no production domain imports Engineering runtime services. | Layer rules and forbidden-import tests. |
| CYC-008 | Validation helpers are imported by production code to reuse fixtures or assertions. | Production may expose documented test seams; production never imports Validation. | Production dependency scan and package classification test. |
| CYC-009 | Generic event bus or shared mutable registry creates an undeclared reverse edge. | No generic event bus, hidden event channel or global mutable dependency registry without a separately approved contract and owner. | Static scan, runtime registration inventory and architecture review. |
| CYC-010 | Shared DTO/model package becomes a semantic owner for types belonging to multiple domains. | Each semantic owner owns its contract meaning; shared types require explicit ownership and CAP justification. | Contract ownership registry and type ownership review. |
| CYC-011 | Android imports Windows internals to reuse desktop functionality. | Future Android client depends only on an approved application-facing contract. | Future-phase architecture boundary test. |
| CYC-012 | An adapter or generic command wraps a prohibited order/account action. | SAFE-001 through SAFE-007 apply to every alias, adapter and runtime route. | Negative action-path tests and configuration/dependency audits. |

### 3.3 Required direction for callbacks and events

A callback is a dependency, even if it is not expressed as a normal import. Before accepting any callback, event subscription, plugin registration or runtime hook, the design must record:

- who owns the callback/event contract;
- who may publish and who may subscribe;
- whether the callback creates a reverse compile-time dependency;
- lifecycle, cancellation and error propagation;
- ordering, duplication and retry behavior;
- whether the channel can bypass authorization or freshness checks.

Until this is documented, the channel is prohibited. Do not introduce an event bus to avoid a dependency edge.

## 4. Boundary clarifications required before package mapping

The declared graph is directionally consistent, but these distinctions must be preserved during implementation design:

1. **Engineering has two separate concerns.** Build/CI/dependency governance can be prepared early. Runtime composition is an outermost mechanism that imports selected services/adapters. Neither concern gives Engineering ownership of domain policy. Domain packages must not import Engineering to obtain runtime services.
2. **Data Storage is not a universal repository owner.** Each domain owns its own semantic repository port. Storage implements those ports. A storage adapter's dependency on a domain-owned port is an implementation relationship, not permission for domain code to import Storage.
3. **Validation is not a production dependency.** Its test harness can depend on published contracts and supported test seams; production modules cannot depend on Validation.
4. **Windows Platform is a mechanism provider.** It must not import Vision, Chart Engine, Intelligence, MT5 Tools or Interaction policy to decide what action to take.
5. **Interaction is the safety orchestration boundary.** Tool proposals, chart geometry and platform primitives are inputs to authorization; none of them independently grants execution permission.
6. **Clock ownership remains consumer-side.** No shared clock/global clock service is approved. Engineering supplies adapters through composition; it does not own consumer clock ports.
7. **Branch names do not establish package boundaries.** No package path, shared-kernel package or import root is approved by this sequence.

## 5. Safe integration sequence — gated, not blind merge order

The following is the recommended sequence for integrating completed, reviewed work. It does not authorize any merge now.

| Stage | Workstream | Integration prerequisites | Required exit evidence |
|---|---|---|---|
| I-00 | Architecture governance / docs | Approved CAP register, contract registry, edge matrix and ownership decisions. | Traceability review; unresolved decisions remain explicitly OPEN; no accidental package mapping. |
| I-01A | Engineering — build and quality foundation | Constitution and repository governance reviewed. | Reproducible environment, dependency lock, lint/type/test/security pipeline and fail-closed CI behavior. |
| I-01B | Validation — independent test foundation | Public contract/test-seam policy defined; no production dependency. | Test harness can test contracts independently; reports PASS/FAIL/BLOCKED without weakening criteria. |
| I-02 | Windows Platform | CT-WIN-001/002/003 schemas and supported target matrix sufficiently defined. | Real Windows target identity, capture, display geometry and narrow primitive evidence; failure/unknown cases fail closed. |
| I-03 | Vision | Windows capture contract and CT-VIS contracts approved. | Real image/OCR corpus, provenance, immutable observations, uncertainty and negative tests. |
| I-04 | Chart Engine | Vision observation contract and display geometry contract approved. | Chart identity/region, viewport and coordinate validity/invalidation evidence. |
| I-05 | Intelligence | Validated Vision and Chart contracts plus labeled evaluation corpus. | Descriptive-only results, calibrated uncertainty, abstention and no side effects. |
| I-06 | MT5 Tools | Intelligence and Chart contracts plus inventory from the actual supported MT5 build. | Build-backed catalog and proposal/lifecycle behavior; no input execution or permission authority. |
| I-07 | MT5 Interaction | Tools, Chart, Vision and Windows contracts; action allowlist and approval UX decision. | Human approval, target/freshness revalidation, narrow execution, fresh post-action verification and prohibited-action denial. |
| I-08 | Data Storage adapters | Domain-owned repository ports and data-governance decision approved for each record class. | Adapter conformance, migration/transaction/integrity/recovery/privacy evidence; no domain-to-storage import. |
| I-09 | Engineering — runtime composition | Selected services/adapters and lifecycle contracts individually accepted. | Explicit wiring, configuration validation, startup rollback, cancellation, shutdown and no service locator. |
| I-10 | Validation — integrated qualification | All required contracts and target-environment components available. | Independent end-to-end, negative, fault, soak, recovery and release acceptance evidence. |
| I-FUTURE | Android Platform | Current PC product independently completed and future requirements/security architecture separately approved. | Separate client contract, identity/security, compatibility and acceptance plan. |

### 5.1 Parallel work that is safe

Parallel work is allowed only when it does not require guessing another owner's contract:

- Engineering build/quality foundation and Validation harness can progress in parallel with contract refinement.
- Windows Platform can refine target support evidence while Vision defines its consumer requirements, but the capture contract must be approved before integration.
- Data Storage can evaluate storage mechanisms and recovery evidence while domain owners define repository semantics; it must not invent or own domain repository ports.
- Validation can author contract tests as contracts stabilize; test readiness does not mean production implementation is accepted.
- Android remains deferred and must not consume current implementation capacity as if it were a current-release dependency.

### 5.2 Merge gate for every stage

No stage is merge-ready until all applicable items are demonstrated:

1. PR scope maps to named CAP IDs and approved contract IDs.
2. Changed files belong to the owning workstream; no cross-owner reach-through.
3. Public contract and compatibility impact are reviewed.
4. All required CI checks pass on the exact PR head SHA.
5. No test is skipped, weakened, hidden, or relabeled to obtain green status.
6. Architecture allowlist, denylist and cycle checks pass against the actual package graph.
7. Runtime evidence is supplied where the capability touches Windows/MT5.
8. Validation independently reviews acceptance evidence.
9. No unresolved safety issue or undocumented dependency remains.
10. Explicit user approval is obtained before any merge to a protected integration target or `main`.

A green CI run on a different commit does not qualify the PR head. A successful documentation check does not prove runtime behavior.

## 6. Branch strategy correction

The observed branch state requires a controlled branch-governance step before feature implementation:

- Do not assume the ten feature branches are independent merely because they have different names.
- Do not merge the same initial commit repeatedly.
- Do not force-update or rebase shared branches without an explicit branch plan and review of current refs.
- The separate Branch Governance record recommends `development` as the sole integration base for current-release feature work, but owner approval remains pending. Until approval, do not create or move feature refs on the assumption that this proposal is enforced.
- For every workstream, establish a distinct, reviewable commit history only when its scope, owner, base ref and acceptance contract are approved.
- Keep Android future-only.
- Keep `main` unchanged until the user explicitly authorizes a reviewed PR merge.

## 7. Audit verdict

| Area | Result | Meaning |
|---|---|---|
| Declared edge graph | PASS — design-level only | The registered candidate edges admit an acyclic topological layering. |
| Indirect/hidden cycles | BLOCKED — source evidence absent | Threats and prohibitions are enumerated; no executable import/runtime graph exists to prove their absence. |
| Package/import enforcement | BLOCKED | Package roots and exact contract schemas remain OPEN. |
| Ten feature branch independence | NOT PROVEN — observed Git refs | All ten feature refs remain at the common development base; they are reserved refs, not evidence of independent feature implementation. This is not a defect before scoped work is authorized. |
| Feature implementation readiness | BLOCKED | No feature source tree or accepted runtime evidence is present in the inspected workstream tree. |
| Integration readiness | BLOCKED | No PRs were present; branch base and governance strategy require explicit approval. |
| Main branch integrity | PASS — observed snapshot | `main` remained at the reviewed SHA during this audit. |

## 8. Required next decisions

Before implementation begins, the next review must settle:

1. The authoritative integration base branch and the relationship between `development`, feature workstreams and `main`.
2. The exact contract registry entries and schemas for the first Windows/Vision/Chart boundaries.
3. The minimum package/import mapping needed to enforce the first dependency layer without prematurely fixing the entire package tree.
4. The repository protection and required-check policy, verified against actual GitHub settings.
5. The first implementation PR's exact scope, owner, acceptance tests and independent reviewer.

No source/package placeholder should be created to make a branch appear active. No merge is performed by this document.

**Final conclusion:** the declared architecture graph is acyclic at the documented level, but the real code graph is not yet available to audit. The ten feature refs are not independently developed. The correct next action is to settle branch governance and the first contract/package boundary, then begin one narrow, evidence-backed implementation slice — not to merge ten empty workstreams in bulk.
