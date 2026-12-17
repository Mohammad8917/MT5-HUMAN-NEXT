# MT5-HUMAN-NEXT — PH-01 Dependency Edge Authorization Matrix

**Status:** Controlled architecture proposal — not implementation authorization  
**Phase:** PH-01 — dependency governance  
**Date:** 2026-12-16  
**Repository:** `Mohammad8917/MT5-HUMAN-NEXT`  
**Working branch:** `docs/engineering-constitution-2026`  
**Governing records:**
- `docs/ENGINEERING_CONSTITUTION_2026.md`
- `docs/requirements/PH00_BASELINE_AND_PRODUCT_CAPABILITY_REGISTER.md`
- `docs/architecture/CROSS_WORKSTREAM_CONTRACTS_AND_DEPENDENCY_DESIGN_2026.md`
- `docs/architecture/DOMAIN_OWNERSHIP_DEPENDENCY_MATRIX_2026.md`
- `docs/architecture/SYSTEM_ARCHITECTURE_MAP_2026.md`
- `docs/architecture/PH01_ARCHITECTURE_DECISIONS_AND_OWNERSHIP_RESOLUTION.md`
- `docs/requirements/CAPABILITY_ACCEPTANCE_MATRIX_PH01.md`

> This matrix authorizes architectural direction only. It does not create packages, imports, APIs, runtime services, branches, or implementation permission. Every edge remains conditional on its named use case, approved public contract, package mapping, and enforceable test. Unresolved decisions remain OPEN.

## 1. Purpose and governing interpretation

This record converts the candidate dependency graph into an edge-by-edge authorization register. Its purpose is to prevent accidental coupling, ownership drift, infrastructure leakage, hidden runtime reach-through, and cycles before package mapping or implementation begins.

The words **consumer** and **provider** describe compile-time dependency direction: the consumer is permitted to depend on the provider's published contract. They do not imply that the provider calls the consumer at runtime.

Four concepts must remain separate:

1. **Semantic ownership:** who defines the meaning, invariants, validity and lifecycle of information or decisions.
2. **Contract dependency:** which public contract a consumer is allowed to reference.
3. **Runtime information flow:** which component produces, passes, transforms or consumes data during a use case.
4. **Adapter implementation:** which component implements an infrastructure or platform mechanism.

A runtime message flowing from A to B does not, by itself, authorize A to import B. The approved port and composition design determine compile-time direction.

## 2. Authorization vocabulary

| Status | Meaning | Implementation consequence |
|---|---|---|
| ALLOW-CONDITIONAL | Direction and purpose are architecturally permitted, subject to all edge gates. | No import until contract, CAP/use case, package mapping and architecture test are approved. |
| DENY | Direction or behavior violates an ownership/safety boundary. | Must fail architecture checks; no exception by convenience. |
| FUTURE-ONLY | Reserved for a separately approved future phase. | No current-release package, dependency or runtime activation. |
| OPEN-BLOCKED | Required evidence or decision is missing. | Fail closed; do not infer a default or create a placeholder dependency. |
| TEST-ONLY | Allowed only in independent test/validation scope through public seams. | Production dependency is prohibited. |

**No blanket authorization:** an allowed row is not permission to import every symbol or every module from the provider. Only the named public contract, for the named CAP/use case, may cross the boundary.

## 3. Edge authorization register

### 3.1 Product and platform edges

| Edge ID | Consumer → provider | Contract boundary | CAP / use-case basis | Authorized purpose | Explicitly excluded | Status |
|---|---|---|---|---|---|---|
| DEP-001 | Vision → Windows Platform | CT-WIN-002 | CAP-OBS-001, CAP-OBS-002 | Request/receive a validated capture frame whose source-window identity, freshness and capture metadata are carried by CT-WIN-002; CT-WIN-001 is a provider-side precondition, not a direct Vision dependency. | Windows APIs, HWND/PID manipulation, focus control, native capture implementation details. | ALLOW-CONDITIONAL |
| DEP-002 | Chart Engine → Vision | CT-VIS-001, CT-VIS-002 | CAP-VIS-001, CAP-CHART-001, CAP-CHART-002 | Consume immutable visual observations, OCR tokens, regions, confidence and provenance. | OCR engine objects, vendor SDKs, image-processing private internals, mutation of Vision state. | ALLOW-CONDITIONAL |
| DEP-003 | Chart Engine → Windows Platform | CT-WIN-003 | CAP-OBS-001, CAP-CHART-002 | Consume display geometry/DPI metadata required to interpret coordinate spaces. | Native display APIs, mouse/keyboard input, window-control implementation. | ALLOW-CONDITIONAL |
| DEP-004 | Intelligence → Vision | CT-VIS-002 | CAP-VIS-001, CAP-INTEL-001, CAP-INTEL-002, CAP-INTEL-003, CAP-INTEL-004 | Interpret validated observations and evidence provenance. | OCR execution, image capture, direct access to Vision private modules or mutable pipeline state. | ALLOW-CONDITIONAL |
| DEP-005 | Intelligence → Chart Engine | CT-CHART-001, CT-CHART-002 | CAP-CHART-001, CAP-CHART-002, CAP-INTEL-001, CAP-INTEL-002, CAP-INTEL-003, CAP-INTEL-004 | Consume chart identity, region, viewport and coordinate-validity context for descriptive interpretation. | Coordinate mutation, UI execution, private geometry algorithms or chart-control state. | ALLOW-CONDITIONAL |
| DEP-006 | MT5 Tools → Intelligence | CT-INTEL-001, CT-INTEL-002, CT-INTEL-003, CT-INTEL-004 | CAP-INTEL-001, CAP-INTEL-002, CAP-INTEL-003, CAP-INTEL-004, CAP-TOOLS-002, CAP-TOOLS-003 | Use descriptive chart-state results, uncertainty and evidence references to assess tool suitability. | Trading advice, order intent, execution permission, private classifier internals or reinterpretation of confidence as certainty. | ALLOW-CONDITIONAL |
| DEP-007 | MT5 Tools → Chart Engine | CT-CHART-001, CT-CHART-002 | CAP-CHART-001, CAP-CHART-002, CAP-TOOLS-002, CAP-TOOLS-003, CAP-DRAW-001, CAP-IND-001 | Use chart context and valid geometry to define drawing/indicator specifications. | Mouse injection, transform implementation internals, stale coordinate reuse or independent chart-state mutation. | ALLOW-CONDITIONAL |
| DEP-008 | MT5 Interaction → MT5 Tools | CT-TOOLS-001, CT-TOOLS-002, CT-TOOLS-003 | CAP-TOOLS-001, CAP-TOOLS-002, CAP-TOOLS-003, CAP-DRAW-001, CAP-IND-001, CAP-INT-001, CAP-INT-002 | Consume MT5 Tools catalog/proposals; after an authorized UI action, submit observed managed-object facts to the CT-TOOLS-002 reconciliation operation and receive its managed-object reconciliation result over this same Interaction → Tools dependency. | Treating a proposal or reconciliation result as permission/action success; callback or reverse dependency into Interaction; direct tool-selection policy mutation; direct UI input by MT5 Tools. | ALLOW-CONDITIONAL |
| DEP-009 | MT5 Interaction → Chart Engine | CT-CHART-001, CT-CHART-002 | CAP-CHART-001, CAP-CHART-002, CAP-INT-001, CAP-INT-002 | Revalidate chart identity, viewport generation and coordinate freshness immediately before coordinate-dependent actions. | Private transform internals, direct coordinate mutation, bypassing freshness checks. | ALLOW-CONDITIONAL |
| DEP-010 | MT5 Interaction → Vision | CT-VIS-002 | CAP-VIS-001, CAP-INT-002 | Obtain fresh visual observations and evidence provenance for post-action verification. | Direct OCR-engine execution, reuse of pre-action frames as post-action proof, private Vision pipeline access. | ALLOW-CONDITIONAL |
| DEP-011 | MT5 Interaction → Windows Platform | CT-WIN-001, CT-WIN-002, CT-WIN-003 | CAP-OBS-001, CAP-OBS-002, CAP-INT-001, CAP-INT-002 | Use narrow identity/focus/capture/input capabilities after policy authorization and immediate target revalidation. | Raw unrestricted mouse/keyboard APIs, generic macro execution, order/account-changing actions, hidden retries or policy decisions inside the adapter. | ALLOW-CONDITIONAL |

### 3.2 Composition, persistence and independent validation edges

| Edge ID | Consumer → provider / implementation relation | Contract boundary | CAP / use-case basis | Authorized purpose | Explicitly excluded | Status |
|---|---|---|---|---|---|---|
| DEP-012 | Engineering composition root → selected application services and concrete adapters | CT-ENG-001 | CAP-OPS-001, CAP-QUAL-001 | Construct the approved runtime graph, inject dependencies, validate configuration and coordinate startup/shutdown. | Owning chart interpretation, tool suitability, authorization policy, domain semantics, service locator or global mutable registry. | ALLOW-CONDITIONAL |
| DEP-013 | Data Storage adapter → each domain-owned repository port | CT-DATA-001 plus the owning domain's published repository port | CAP-DATA-001 and the persisted record's owning CAP | Implement persistence for domain-owned records; provide migrations, transaction mechanics, integrity, backup and retention mechanisms under approved policy. | Owning record meaning, domain policy, workflow orchestration, universal CRUD semantics or domain-private decision logic. | ALLOW-CONDITIONAL |
| DEP-014 | Engineering composition root → Data Storage concrete adapters | CT-ENG-001, CT-DATA-001 | CAP-DATA-001, CAP-OPS-001 | Wire each approved domain-owned repository port to its concrete storage adapter. | Domain imports of storage libraries; Storage taking control of domain workflows. | ALLOW-CONDITIONAL |
| DEP-015 | Validation → published contracts and supported test seams | CT-VAL-001 and each tested CT contract, including CT-ANALYTICS-001 | CAP-VAL-001, CAP-INTEL-002, CAP-INTEL-003, CAP-INTEL-004, CAP-TOOLS-003, CAP-ANALYTICS-001, and all other applicable CAPs (21 CAP IDs total) | Independently test contract conformance, architecture boundaries, integration behavior and release evidence. | Production runtime imports of Validation, private test hooks that mutate production state, self-certification in place of independent evidence. | TEST-ONLY |
| DEP-016 | Future Android Platform → approved application-facing client contract | Future contract not yet approved | FUT-ANDROID-001 only | Future authenticated client integration after separate requirements, security and architecture approval. | Windows runtime, local MT5 process/window internals, current-release activation or direct desktop control. | FUTURE-ONLY |

### 3.3 Repository-port direction — mandatory interpretation

ADR-PH01-001 establishes that the domain which owns a record's meaning owns that record's repository port. Therefore:

- A domain may define and consume its own narrow repository port.
- Data Storage implements that port in an adapter.
- The concrete storage adapter may depend on the owning domain's published port to implement it.
- The domain must not import Data Storage, database libraries, migrations or concrete persistence classes.
- Engineering composition wires the implementation to the port.
- No universal repository, generic CRUD abstraction or cross-domain repository ownership is implied.

This is an intentional adapter-to-port implementation dependency, not permission for Storage to own domain semantics.

### 3.4 Time and clock direction — mandatory interpretation

ADR-PH01-003 approves **no shared clock contract and no global clock service**.

- A consumer that requires controllable time owns its narrow port, or receives an explicit timestamp/deadline from its use-case orchestrator.
- Engineering supplies the concrete clock adapter through composition; it does not own the consumer's port or its semantics.
- Event producers own the meaning of their timestamps.
- Elapsed deadlines and timeout measurement require monotonic time; cross-process provenance uses explicitly defined UTC wall-clock instants.
- No domain may import Engineering to obtain time.
- Exact types, precision, serialization and clock-skew policy remain OPEN.

No time-related edge is authorized beyond this responsibility split until the relevant contract is registered.

## 4. Explicit deny matrix

The following are architectural prohibitions, not merely discouraged practices.

| Deny ID | Source | Prohibited target / behavior | Required reason |
|---|---|---|---|
| DENY-001 | Vision | Intelligence, MT5 Tools, MT5 Interaction, Data Storage implementation | Perception must publish evidence; it must not decide, orchestrate, or persist through infrastructure internals. |
| DENY-002 | Chart Engine | OCR vendor internals, native input implementation, Data Storage implementation | Geometry must remain independent from perception engine, execution and persistence mechanics. |
| DENY-003 | Intelligence | Windows APIs, input injection, MT5 Tools private implementation, Data Storage implementation | Analysis is descriptive and side-effect free. |
| DENY-004 | MT5 Tools | Direct OS input, concrete Windows APIs, direct database access, private Vision/Chart Engine modules | Tool proposals and lifecycle semantics do not grant execution or infrastructure authority. |
| DENY-005 | MT5 Interaction | Concrete Windows APIs, unrestricted input surfaces, private domain internals, direct database implementation | Interaction uses published contracts and narrow capabilities; authorization remains centralized here. |
| DENY-006 | Windows Platform | Domain decision modules, tool suitability logic, chart interpretation, order/account operations | Platform adapters provide mechanics only and must not own product policy. |
| DENY-007 | Data Storage | Domain decision modules and Interaction workflow implementation | Storage implements persistence; it is not an application orchestrator or semantic owner. |
| DENY-008 | Engineering | Domain policy decisions, chart/tool decisions, authorization-policy reinterpretation, service locator/global mutable dependency registry | Composition and infrastructure must not absorb product semantics. |
| DENY-009 | Validation | Production runtime imports, hidden production mutation hooks, ownership of production behavior | Independent verification must remain outside production dependency direction. |
| DENY-010 | Android Platform | Windows runtime, local MT5 process/window internals | Future client must remain behind an approved application-facing boundary. |
| DENY-011 | Any production workstream | Another workstream's private module, undocumented shared mutable state, hidden event channel, implicit retry, direct database access outside the approved adapter | Prevent reach-through and hidden coupling. |
| DENY-012 | Any current-release path | Buy/sell/close/modify/new-order/one-click or semantic equivalents; automated order execution; unapproved account-changing behavior | Current-phase safety invariants SAFE-001 through SAFE-007 are system-wide and non-bypassable. |

No exception may be introduced by renaming a forbidden action, wrapping it in a generic command, moving it to an adapter, or routing it through another workstream.

## 5. Runtime flow is not an import graph

The permitted high-level runtime sequence for a full visual-tool workflow is:

1. Windows Platform validates target identity and captures a fresh frame.
2. Vision validates/processes the frame and publishes immutable observations with provenance.
3. Chart Engine derives chart identity, region, viewport and coordinate validity.
4. Intelligence produces a descriptive result with explicit uncertainty.
5. MT5 Tools combines analysis, chart context and the verified native-tool catalog into a proposal.
6. MT5 Interaction revalidates target, freshness, geometry, allowlist and human approval.
7. Windows Platform executes one narrow authorized primitive.
8. MT5 Interaction obtains a fresh frame and verifies explicit postconditions as SUCCESS, FAILURE or UNKNOWN.
9. The owning domain persists its semantic records through its own repository port; the Storage adapter performs the concrete persistence.
10. Validation independently verifies contracts and end-to-end evidence.

This sequence does not mean every workflow needs every component. Observation-only, analysis-only and navigation-only workflows must not acquire unnecessary dependencies, permissions or side effects.

## 6. Edge-level acceptance gates

An edge is not implementation-ready until **all** applicable gates below are satisfied. A missing item is BLOCKED, not implicitly accepted.

| Gate | Required proof |
|---|---|
| G-01 — Requirement trace | Named CAP ID and concrete use case; explain why the consumer needs this provider. |
| G-02 — Ownership | One semantic owner; adapter implementation owner identified separately where applicable. |
| G-03 — Contract | Stable CT ID, public boundary, minimum data, mutability, units, provenance, freshness and failure semantics. |
| G-04 — Direction | Consumer-to-provider direction recorded; reverse dependency explicitly denied unless separately justified by an adapter implementation relationship. |
| G-05 — Safety | SAFE invariants and action authorization cannot be bypassed through the edge or adapter. |
| G-06 — Failure | Missing, malformed, stale, contradictory, unavailable and timeout cases fail closed with typed outcomes. |
| G-07 — Lifecycle | State/resource owner, cancellation, timeout, concurrency and shutdown responsibility are explicit. |
| G-08 — Privacy/security | Data classification, least privilege, secret handling, evidence access and audit needs are addressed. |
| G-09 — Compatibility | Versioning and compatibility policy are recorded; exact schema remains OPEN until approved. |
| G-10 — Tests | Positive, negative, boundary, fault-injection and relevant integration tests are specified. |
| G-11 — Enforcement | Machine-checkable rule can detect both forbidden imports and unauthorized public imports. |
| G-12 — Independent review | Semantic owner and Validation review the edge; approval and evidence are recorded. |

## 7. Build-time and runtime enforcement are separate

### 7.1 Build-time / static enforcement

After package roots are approved, Engineering must derive machine-checkable rules that:

- allow only the approved public contract for each authorized edge;
- deny imports of provider-private modules;
- deny every DENY-matrix edge;
- deny production imports of Validation;
- deny domain imports of OS, GUI automation, OCR vendor and database implementation libraries;
- detect dependency cycles across the complete production import graph;
- detect unapproved third-party dependencies and architecture bypasses;
- fail closed when a package or import cannot be classified.

The exact package paths, import roots and tool configuration are OPEN under ADR-PH01-008/009. Do not invent paths or write a fake green architecture test before package mapping is approved.

### 7.2 Runtime enforcement

Static import checks cannot prove runtime safety. Runtime acceptance must separately prove:

- target process/window identity is revalidated at the action boundary;
- capture and observation freshness are checked before dependent actions;
- coordinate transforms are invalidated after relevant viewport/display changes;
- Interaction alone authorizes sensitive workflows and requires current human approval;
- Windows Platform exposes only narrow primitives and rejects prohibited operations;
- each state-changing action is verified with fresh evidence;
- UNKNOWN outcomes stop dependent actions and are never reported as success;
- persistence failures, cancellation and shutdown do not cause unsafe replay or hidden state divergence.

### 7.3 Required architecture test families

| Test family | Must prove |
|---|---|
| Allowlist tests | Every production import corresponds to a registered edge and public contract. |
| Denylist tests | Each DENY row is rejected, including indirect/transitive reach-through where detectable. |
| Cycle tests | No dependency cycle exists in the complete production graph. |
| Layer tests | Domain code does not import platform, GUI, OCR-vendor or database implementation details. |
| Ownership tests | Only the semantic owner defines or mutates its owned concepts; adapters do not redefine meaning. |
| Validation isolation | No production package imports Validation or test-only code. |
| Safety path tests | No edge or adapter creates an alternate route to prohibited order/account actions. |
| Composition tests | Concrete adapters are wired only at the composition boundary; no hidden global registry is used. |
| Runtime contract tests | Freshness, identity, authorization, postcondition and fail-closed behavior are enforced at real boundaries. |

## 8. Cycles and hidden dependency channels

The following patterns are prohibited:

- A depends on B and B imports A to complete a workflow.
- Two domains exchange private models to avoid defining a public contract.
- A provider calls back into a consumer through an undocumented callback or global registry.
- A generic event bus is used to conceal ownership or bypass the declared edge registry.
- A shared DTO package becomes an unowned dumping ground for domain types.
- Storage becomes a hidden coordinator because multiple domains share its database.
- Engineering becomes a domain service locator.
- Validation fixtures or helper modules are imported by production code.

If a real use case appears to require a cycle, stop and redesign the contract or introduce an explicitly owned orchestration boundary. Do not resolve the cycle by moving business logic into an unowned shared package.

## 9. Open decisions that block final machine authorization

The following remain OPEN and must not be silently decided by this matrix:

| Open ID | Unresolved matter | Accountable lead | Required evidence / decision |
|---|---|---|---|
| OPEN-PH01-01 | Supported Windows/display/DPI/MT5 target matrix | Windows Platform | Actual target installations and repeatable compatibility runs. |
| OPEN-PH01-02 | Native drawing/indicator catalog and UI behavior | MT5 Tools | Inventory captured from the supported installed MT5 build. |
| OPEN-PH01-03 | Coordinate spaces, units, rounding and tolerances | Chart Engine | Controlled chart anchor/zoom/pan/resize/DPI experiments. |
| OPEN-PH01-04 | OCR, chart identity and classification thresholds | Vision / Intelligence | Representative labeled corpus and independent evaluation. |
| OPEN-PH01-05 | Runtime scheduling, threads/processes, queues and cancellation | Engineering with platform owners | Measured workload, fault and soak tests. |
| OPEN-PH01-06 | Action allowlist, approval UX, scope, expiry and revocation | MT5 Interaction | Threat model and action-by-action risk review. |
| OPEN-PH01-07 | Evidence storage, encryption, redaction, retention, backup and recovery | Data Storage | Data classification, privacy/security policy and recovery analysis. |
| OPEN-PH01-08 | Exact public contract types, serialization and compatibility | Each semantic contract owner | Stable semantics and consumer compatibility analysis. |
| OPEN-PH01-09 | Package tree, import roots and branch integration topology | Architecture governance | Approved contract registry, cohesion review and enforcement design. |
| OPEN-PH01-10 | Localization and OCR language support | Vision with MT5 Tools | Product language scope and target UI corpus. |
| OPEN-PH01-11 | Performance, reliability and resource budgets | Engineering | Declared hardware, workload and measured baseline. |
| OPEN-PH01-12 | Repository protection, CODEOWNERS and required CI | Engineering / repository governance | Actual GitHub ruleset/branch settings and governance approval. |

## 10. Decision and change control

A dependency edge may be added, removed or widened only through a reviewed change that includes:

1. CAP/use-case justification and impact analysis.
2. Semantic owner and adapter owner confirmation.
3. Contract change with explicit compatibility and failure behavior.
4. Updated allowlist and denylist consequences.
5. Positive and negative architecture tests, including proof that prohibited paths remain blocked.
6. Review by affected owners and independent Validation.
7. Recorded approval before implementation.

A failing architecture test is not a reason to weaken or skip the rule. Investigate the implementation, contract or test oracle. A requirement change requires the controlled product/architecture decision process.

## 11. Readiness conclusion

**Architecture direction:** documented as conditional candidate edges and explicit prohibitions.  
**Final package/import authorization:** NOT GRANTED — package mapping and several target-dependent decisions remain OPEN.  
**Implementation readiness:** BLOCKED until all relevant edge gates are satisfied.  
**Runtime safety proof:** NOT ESTABLISHED by this design document.  
**Architecture tests:** specified as required evidence; not implemented or claimed passing by this record.

This matrix is a governance artifact. It does not assert that any package, import rule, runtime capability, test or CI enforcement already exists.
