# MT5-HUMAN-NEXT — PH-01 Architecture Decisions and Ownership Resolution

**Status:** Reviewed design decisions for responsibility ownership; implementation mapping remains gated.  
**Phase:** PH-01 — architecture and ownership resolution  
**Date:** 2026-12-16  
**Working branch:** `docs/engineering-constitution-2026`  
**Decision basis:** PH-00 capability register, PH-01 acceptance matrix, Architecture Decision 001, System Architecture Map, Domain Ownership and Dependency Matrix, Cross-Workstream Contracts.

> This record resolves only decisions supported by the approved product scope and existing contract design. It does not invent target-specific facts, package paths, API schemas, performance limits, or runtime compatibility. A decision in this document is a design constraint, not evidence of implementation.

## 1. Decision summary

| ID | Decision | Status | Accountable owner |
|---|---|---|---|
| ADR-PH01-001 | Repository-port semantic ownership | DECIDED | Each domain semantic owner; Data Storage owns adapter implementation |
| ADR-PH01-002 | Application orchestration boundary | DECIDED | MT5 Interaction owns sensitive UI use-case workflow; Engineering owns composition mechanism |
| ADR-PH01-003 | Time and clock responsibility split | DECIDED | Consumer owns any required clock port; Engineering supplies the composed clock adapter; event producer owns timestamp meaning |
| ADR-PH01-004 | Workstream versus package boundary | DECIDED | Architecture governance; each CAP owner remains accountable |
| ADR-PH01-005 | Validation independence | CONFIRMED | feature/validation |
| ADR-PH01-006 | Current-phase safety policy ownership | CONFIRMED | feature/mt5-interaction for interaction authorization; system invariants governed centrally |
| ADR-PH01-007 | Runtime concurrency/scheduling | OPEN — target evidence required | feature/engineering with Windows Platform and Vision |
| ADR-PH01-008 | Package tree and public import roots | OPEN — contracts and implementation mapping required | Architecture governance; CAP owners |
| ADR-PH01-009 | Contract schemas and compatibility/versioning | OPEN — defer exact types | Semantic owner of each contract |
| ADR-PH01-010 | Windows/MT5 support matrix and native tool catalog | OPEN — target inspection required | Windows Platform / MT5 Tools |
| ADR-PH01-011 | Coordinate system and transform tolerances | OPEN — target experiments required | Chart Engine |
| ADR-PH01-012 | Data governance and recovery objectives | OPEN — policy and workload required | Data Storage with product/security approval |

## 2. ADR-PH01-001 — Repository-port semantic ownership

**Decision:**
- The domain/workstream that owns a record's meaning owns the repository port/interface for that record.
- `feature/data-storage` owns concrete persistence adapters, database schema/migrations, transaction mechanics, backup/restore and retention mechanisms.
- Application composition wires semantic repository ports to Data Storage implementations.
- A domain consumer must not import a database library or depend on Data Storage implementation details.
- A cross-domain transaction is not implied by sharing one database. Its consistency boundary must be specified by the use case and approved contract.

**Examples:**
- Vision owns the meaning and invariants of visual observations/evidence metadata; Data Storage persists them through an adapter.
- Chart Engine owns chart identity/viewport record semantics; Data Storage persists them through an adapter if persistence is required.
- MT5 Interaction owns approval/action/verification record semantics; Data Storage persists them through an adapter.
- Intelligence owns analysis-result semantics; Data Storage does not reinterpret confidence or analysis meaning.

**Rationale:** Persistence is an infrastructure mechanism. If Storage owns domain repository semantics, domain meaning leaks into infrastructure and consumers become coupled to database choices. If every domain imports the storage implementation, dependency direction is inverted.

**Required proof before implementation:** For each persisted record, document semantic owner, repository port, adapter owner, transaction boundary, consistency guarantees, error mapping, retention class and tests. Do not create a universal repository or generic CRUD interface by default.

## 3. ADR-PH01-002 — Application orchestration boundary

**Decision:**
- Do not create a separate generic Application workstream, branch or package at this stage.
- `feature/mt5-interaction` owns the end-to-end use-case workflow for authorized visual navigation, drawing/indicator interaction, human approval, execution coordination and post-action verification.
- `feature/engineering` owns the composition-root mechanism: explicit construction, dependency wiring, configuration validation, startup/readiness and application shutdown coordination.
- Each domain owns its own decisions and state transitions; the composition root must not absorb domain policy.
- If a future use case is found that is not an interaction workflow and cannot coherently belong to an existing semantic owner, raise a new architecture decision with concrete CAP evidence before introducing an Application package.

**Rationale:** A generic orchestration package without a distinct use case would duplicate ownership and create a pass-through layer. Interaction already owns the safety-sensitive workflow. Engineering already owns composition/lifecycle mechanisms. These responsibilities are related but not interchangeable.

**Forbidden:** Engineering deciding tool suitability, Vision coordinating UI actions, MT5 Tools injecting input, or a new Application package becoming an unowned home for business logic.

## 4. ADR-PH01-003 — Time and clock responsibility split

**Decision:**
- There is **no shared clock contract or global clock service** approved at this stage. Do not create a shared-kernel abstraction merely to centralize time.
- The component that owns an event owns the semantic meaning and capture point of its timestamp (capture, observation, decision, approval, action, verification or persistence).
- A component that needs controllable time defines the narrowest clock port at its own boundary, or receives an explicit timestamp/deadline from its owning use-case orchestrator. Domain code must not import Engineering to obtain time.
- `feature/engineering` owns the composition/infrastructure mechanism for supplying deterministic clock adapters and test clocks; it implements consumer-owned ports where required but does not own those ports' semantics.
- Elapsed-time deadlines, timeout measurement and expiry comparisons use a monotonic time source. Cross-process/event provenance uses an explicitly defined UTC wall-clock representation. Wall-clock values must not be used alone to measure elapsed duration.
- A wall-clock jump must not extend or shorten a monotonic timeout. Timezone is a presentation concern; persisted event instants must not depend on the viewer's local timezone.
- No domain component may silently call a global/system clock when deterministic time injection is required by its contract.

**Rationale:** The port belongs to the consumer that needs the capability, preserving dependency direction. Engineering composes and supplies the mechanism without becoming a domain dependency or creating an unnecessary shared kernel.

**Still open:** Exact consumer ports, UTC serialization format, precision, monotonic implementation, cross-process clock-skew policy and platform behavior. These must be specified in the contract registry before implementation.

## 5. ADR-PH01-004 — Workstreams are not packages

**Decision:**
- The ten existing Git branches remain collaboration/workstream boundaries only.
- Branch existence does not establish a package, module, service, bounded context, runtime process or deployment unit.
- The default deployment shape remains a modular monolith unless measured evidence and a separately approved architecture decision justify distribution.
- A workstream may own multiple cohesive modules; a module must have one accountable semantic owner.
- No package, placeholder source file, service, shared-kernel package or extra branch is created solely to mirror the branch list or diagram.
- The final branch-to-package mapping is approved only after public contracts, import direction, resource lifecycle and test seams are defined.

**Rationale:** Branch topology optimizes collaboration and integration. Package topology must optimize cohesion, ownership, change isolation and dependency control. Treating them as identical creates artificial boundaries and unnecessary coupling.

## 6. ADR-PH01-005 — Independent validation

**Decision confirmed:**
- `feature/validation` owns independent contract, architecture, integration and release acceptance evidence.
- It does not own or implement production feature behavior.
- Production workstreams may expose documented test seams but may not depend on Validation at runtime.
- Critical acceptance claims require reproducible evidence and independent review appropriate to risk.
- A green mock/unit suite cannot be represented as target-runtime proof.

## 7. ADR-PH01-006 — Safety policy ownership

**Decision confirmed:**
- The system-wide safety invariants SAFE-001 through SAFE-007 are immutable product constraints for the current phase and apply to every workstream and adapter.
- `feature/mt5-interaction` owns the semantic authorization policy, human-approval lifecycle, action allowlist and denial decisions for sensitive UI interactions.
- `feature/windows-platform` owns only narrow platform input primitives and must not possess policy authority or unrestricted order/account-changing capability.
- MT5 Tools may propose chart-tool operations; a proposal is not permission.
- Independent Validation verifies enforcement across all routes and aliases.
- No current-phase implementation path may place, modify or close an order, perform one-click trading, or perform a semantic equivalent.

This assigns enforcement responsibility without allowing any workstream to weaken the system invariant.

## 8. Explicitly retained open decisions

These items cannot be responsibly finalized from documentation alone:

| Open ID | Decision required | Evidence needed | Accountable lead |
|---|---|---|---|
| OPEN-PH01-01 | Supported Windows, display/DPI and MT5 build matrix | Actual target installations and repeatable compatibility runs | Windows Platform |
| OPEN-PH01-02 | Native drawing/indicator catalog, names, parameters and UI behavior | Inventory captured from the supported installed MT5 build | MT5 Tools |
| OPEN-PH01-03 | Exact coordinate spaces, units, rounding and transform tolerances | Controlled chart anchor/zoom/pan/resize/DPI experiments | Chart Engine |
| OPEN-PH01-04 | OCR/chart identity/classification thresholds and confidence calibration | Permission-cleared, representative labeled corpus and independent evaluation | Vision / Intelligence |
| OPEN-PH01-05 | Runtime scheduling, threads/processes, queues, deadlines and cancellation | Measured capture/OCR/UI workloads and fault/soak tests | Engineering with platform owners |
| OPEN-PH01-06 | Exact action allowlist, approval UX, scope, expiry and revocation | Threat model, user workflow and action-by-action risk review | MT5 Interaction |
| OPEN-PH01-07 | Evidence storage, encryption, redaction, retention, backup and recovery targets | Data classification, privacy/security policy and workload/recovery analysis | Data Storage |
| OPEN-PH01-08 | Exact public contract types, serialization and compatibility/versioning | Stable semantic requirements and consumer compatibility analysis | Each semantic contract owner |
| OPEN-PH01-09 | Package tree, import roots and branch integration topology | Contract registry, cohesion review, dependency enforcement design | Architecture governance |
| OPEN-PH01-10 | Localization/OCR language support and UI variation policy | Product language scope and target UI corpus | Vision with MT5 Tools |
| OPEN-PH01-11 | Performance, reliability and resource budgets | Declared target hardware, workload profile and measured baseline | Engineering |
| OPEN-PH01-12 | Repository protections, CODEOWNERS and required CI enforcement | Actual GitHub ruleset/branch settings and governance approval | Engineering / repository governance |

An OPEN item is not a defect if it is explicitly blocked on evidence. It becomes a defect if implementation silently assumes an answer or bypasses the decision gate.

### 8.1 Crosswalk between ADR decision IDs and evidence/open-item IDs

The ADR-PH01-007 through ADR-PH01-012 identifiers and OPEN-PH01-01 through OPEN-PH01-12 identifiers are separate registers; their numbers are not interchangeable. This crosswalk records relationships without closing either record.

| ADR decision | Related open item(s) | Relationship |
|---|---|---|
| ADR-PH01-007 — Runtime concurrency/scheduling | OPEN-PH01-05 | Runtime scheduling, queues, deadlines and cancellation evidence |
| ADR-PH01-008 — Package tree/import roots | OPEN-PH01-09 | Package/import mapping and integration topology |
| ADR-PH01-009 — Contract schemas/compatibility | OPEN-PH01-08 | Exact public types, serialization and compatibility/versioning |
| ADR-PH01-010 — Windows/MT5 support and native catalog | OPEN-PH01-01, OPEN-PH01-02 | Target matrix and real native-tool inventory |
| ADR-PH01-011 — Coordinate system/tolerances | OPEN-PH01-03 | Coordinate spaces, units, rounding and measured tolerances |
| ADR-PH01-012 — Data governance/recovery | OPEN-PH01-07 | Evidence privacy, encryption, retention, backup and recovery |

OPEN-PH01-04, OPEN-PH01-06, OPEN-PH01-10, OPEN-PH01-11 and OPEN-PH01-12 remain independently tracked; they are not silently absorbed into ADR-PH01-007 through ADR-PH01-012.

## 9. Dependency consequences

The decisions above require the following dependency direction:

- Domain semantic owners define their own ports/contracts.
- Data Storage implements persistence adapters and is composed from outside the domain.
- Windows Platform implements OS/process/window/display/capture/input mechanics; it does not depend on domain decisions.
- Vision consumes capture contracts and publishes observations; it does not control MT5.
- Chart Engine consumes observation/display contracts and publishes chart/viewport semantics; it does not inject input.
- Intelligence consumes validated observations/chart context and publishes descriptive results; it does not control UI or persist through database internals.
- MT5 Tools consumes descriptive results/chart context and publishes tool proposals/managed-object semantics; it does not inject input.
- MT5 Interaction consumes approved proposals and platform ports to coordinate authorization, interaction and verification.
- Engineering composes concrete adapters and owns lifecycle mechanisms; it does not become a domain policy layer.
- Validation consumes public contracts and test evidence; production modules do not import Validation.
- Android remains a future client boundary and may depend only on an approved application-facing contract, never on Windows/MT5 internals.

Every concrete dependency edge still requires a named CAP/use case and architecture test. This list is not permission to create all possible imports.

## 10. Governing-record consistency and remaining validation

### 10.1 Current document-level consistency checks — 2026-12-17

The following checks were performed against the exact documentation-branch snapshot immediately before this reconciliation commit. Blob identities are recorded to make the review reproducible:

- Cross-workstream contracts: `836cbfccda2bde5350043c0ff22bb46803bfec54`.
- Domain ownership matrix: `8b1ff960ed62c01ea3f6f2f64e322581651ec29e`.
- Dependency-edge authorization matrix: `f2abbd6131baa36b15d1f1ab644f10a15b392d2b`.
- PH-00 capability register: `a31bf10eba98ec60fe43d13087c70f65bcb178fe`.
- PH-01 acceptance matrix: `935e11c62edb355be36a188f065c94535b480cf5`.
- PH-01 traceability audit: `ab2f8899bc479daa174002d3189843d42c982157`.

The document-level review establishes:

1. ADR-PH01-001 keeps domain semantic repository-port ownership separate from Data Storage adapter implementation.
2. ADR-PH01-002/003 preserve the distinction between Interaction-owned sensitive workflow orchestration, Engineering-owned composition, consumer-owned clock ports and producer-owned timestamp meaning.
3. PH-00 and the PH-01 Acceptance Matrix contain 21 CAP identifiers; the supplemental traceability audit records an exact 21-CAP match, 21 CT identifiers and 16 dependency authorization records.
4. Level 4 CAPs and contracts are represented in the current capability, acceptance, contract and dependency records. The supplemental audit records the corrected dependency direction and explicitly retains unresolved contract semantics.
5. The storage and evidence lifecycle audit retains DS-01 through DS-10 as open design/evidence obligations; no database, blob store, retention period, encryption/key-management scheme or recovery target is selected here.

These are static document-consistency findings only. They do not prove executable dependency conformance, runtime behavior, target MT5 compatibility or independent Validation acceptance.

### 10.2 Remaining work before PH-01 completion

1. **Independent Validation review remains OPEN.** Require a separate review tied to exact source SHAs, reviewer identity, findings and disposition. The authoring audit is not independent acceptance.
2. **Executable dependency enforcement remains BLOCKED.** The current repository snapshot has no production source tree, package roots or executable import graph. Do not claim architecture-test PASS until the approved package mapping and real source tree exist.
3. **Contract semantic completeness remains NOT PROVEN.** All 21 CT entries require boundary-specific review of typed input/output schemas, error taxonomy, timeout/cancellation/retry applicability, lifecycle/concurrency, compatibility/versioning and positive/negative/adapter tests. A missing dimension may be marked NOT APPLICABLE only with a contract-specific rationale and owner approval.
4. **Storage governance remains OPEN/BLOCKED.** DS-01 through DS-10 remain unresolved; privacy/access/deletion and backup/recovery require approved policy and workload evidence.
5. **Target qualification remains BLOCKED.** Supported Windows/MT5 builds, native drawing/indicator availability, coordinate tolerances and real UI behavior require target-environment evidence.
6. **Repository enforcement remains NOT PROVEN.** The live snapshot reports no active rulesets, all listed branch refs as unprotected, no observed Actions runs and no CODEOWNERS file; administrative branch-protection detail was not accessible to the audit integration.

This record does not close any target-dependent open decision in sections 1 or 8.

## 11. Decision status and implementation gate

**Decided in this record:** repository-port ownership split; application orchestration split; time/clock responsibility split; workstream/package distinction; independent validation role; current-phase safety policy ownership.

**Not decided:** target compatibility, native tool inventory, numeric thresholds, runtime concurrency, exact contract schemas, package tree, branch integration topology, data governance details and GitHub enforcement.

This record does not authorize implementation, branch creation, package creation, CI-policy mutation, PR merge or changes to `main`. Those require separate explicit authorization and their own evidence gates.

**Current truth:** design decisions have been recorded; no runtime behavior or implementation is claimed.
