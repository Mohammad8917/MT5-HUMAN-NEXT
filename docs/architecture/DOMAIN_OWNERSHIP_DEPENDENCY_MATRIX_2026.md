# MT5-HUMAN-NEXT — Domain Ownership and Dependency Matrix 2026

**Status:** Proposed ownership baseline; implementation mapping requires PH-00/PH-01 evidence and approval  
**Date:** 2026-12-16  
**Repository:** `Mohammad8917/MT5-HUMAN-NEXT`  
**Branch:** `docs/engineering-constitution-2026`  
**Architecture decision:** `docs/architecture/ARCHITECTURE_DECISION_001_RESPONSIBILITY_DEPENDENCIES_CONTRACTS.md`  
**System map:** `docs/architecture/SYSTEM_ARCHITECTURE_MAP_2026.md`  
**Constitution:** `docs/ENGINEERING_CONSTITUTION_2026.md`

> This matrix establishes proposed single ownership and dependency boundaries. It does not assert that the listed packages, contracts, adapters, tests, or runtime capabilities exist. Final ownership must be reconciled with approved product requirements, actual platform constraints, and acceptance criteria before implementation.

## 1. Decision rules

1. Every capability has one accountable owner. Contributors and consumers may be multiple; accountable ownership is not.
2. A consumer depends only on a producer's documented public contract, never on private implementation details.
3. A dependency is allowed only when a concrete use case requires it and the contract is documented.
4. No circular dependencies, hidden imports, service-locator access, or shared mutable state across domain boundaries.
5. The producer owns the meaning and invariants of its public data. Storage owns persistence representation, not domain semantics.
6. Cross-cutting policy has one policy owner and explicitly listed enforcement points. Enforcement by multiple layers does not create multiple policy owners.
7. A branch name does not confer architecture ownership. The mapping below is provisional until the branch/package/PR plan is separately approved.
8. When a contract, owner, or failure behavior is unclear, stop at the design gate; do not create speculative abstractions or implement against assumptions.

## 2. Ownership vocabulary

- **A — Accountable owner:** exactly one domain/workstream answerable for the capability and its public contract.
- **R — Responsible implementer:** the team/workstream performing the implementation; may be delegated, but accountability remains with A.
- **C — Consulted:** must review a change because its contract or behavior is affected.
- **Consumer:** uses the public contract; this does not grant ownership of the producer's implementation.
- **Forbidden dependency:** direct import or runtime reach-through prohibited even if technically possible.

This is a capability ownership matrix, not a staffing assignment. One owner is assigned per row; the same workstream may own several closely related capabilities.

## 3. Proposed single-owner capability matrix

| Capability / asset | A: sole owner | Public contract supplied | Typical consumers | Explicit non-ownership |
|---|---|---|---|---|
| Pixel capture request/result semantics | Windows Platform | Capture port, frame metadata, capture failure contract | Vision, Application | OCR interpretation, chart meaning |
| Windows process/window identity and focus primitives | Windows Platform | Window identity and focus ports with verifiable identity | Application / Interaction | Authorization policy, chart analysis |
| OS display geometry, DPI and native input primitives | Windows Platform | Display geometry and narrow input capability ports | Chart Engine (geometry metadata), Interaction | Price/time transform, action planning |
| Image normalization and preprocessing semantics | Vision | Normalized image/region result contract | OCR stage, Chart Engine where needed | Native capture implementation, chart strategy |
| OCR engine integration, text and token provenance | Vision | OCR result, bounding boxes, confidence and provenance contract | Chart Engine, Intelligence | Window focus, chart decision |
| Visual observation and evidence provenance semantics | Vision | Immutable observation/evidence metadata contract | Intelligence, Storage adapter, Validation | Database schema and retention implementation |
| Chart identity and chart-region model | Chart Engine | Chart identity and region contract | Intelligence, MT5 Tools, Interaction | OCR engine implementation |
| Viewport and coordinate transform semantics | Chart Engine | Versioned viewport/transform contract with freshness and invalidation | MT5 Tools, Interaction | Mouse injection, market interpretation |
| Descriptive chart-state interpretation | Intelligence | Analysis result, uncertainty and evidence-reference contract | MT5 Tools, approved presentation/diagnostics, Validation (test-only) | Pixel capture, order execution, UI mutation |
| Tool/indicator runtime inventory semantics | MT5 Tools | Discovered capability catalog and provenance contract | MT5 Tools selection logic, MT5 Interaction, Validation (test-only); Intelligence is an input provider through CT-INTEL contracts, not a catalog consumer | OS-level discovery mechanism unless specifically delegated |
| Tool suitability and drawing/indicator specifications | MT5 Tools | Typed proposal/specification contract | MT5 Interaction, Validation (test-only); Intelligence and Chart Engine provide inputs, not consume proposals | Actual mouse/keyboard execution, chart coordinate implementation |
| Drawing/indicator ownership and lifecycle semantics | MT5 Tools | Managed-object identity, lifecycle and verification contract | MT5 Interaction; Data Storage adapter only through the MT5 Tools-owned repository port where persistence is required; Validation (test-only) | Arbitrary user-object mutation |
| Interaction use-case orchestration | MT5 Interaction | Authorized interaction request/result contract | MT5 Interaction workflow; Validation (test-only). MT5 Tools supplies proposals and is not a consumer of Interaction-owned verification contracts | Windows API implementation, chart classification |
| Authorization, allowlist and human-confirmation policy | MT5 Interaction | Policy decision and approval-state contract | MT5 Interaction workflow; Validation (test-only). Windows Platform receives only narrow authorized primitives, never policy authority | Windows adapter receiving policy authority, Domain analysis, unrestricted input |
| Post-action visual verification workflow | MT5 Interaction | Verification result and failure contract | Application composition, Validation | Windows Platform supplies fresh capture; Vision supplies observations; MT5 Tools receives only tool-owned reconciliation data, not the Interaction verification contract |
| Database schema, migrations and transactions | Data Storage | Concrete persistence adapter contracts and migration/transaction guarantees | Composition root; semantic repository-port adapters | Domain truth, domain repository-port semantics and domain decision policy |
| Domain repository ports | Each domain semantic owner (e.g. Vision, Chart Engine, Intelligence, MT5 Tools, MT5 Interaction) | Domain-specific repository port for its own records, only where persistence is required | Application/use-case composition; Data Storage adapter implements the port | Database libraries, schema/migration mechanics and other domains' private records |
| Evidence byte storage, integrity, backup and retention mechanisms | Data Storage | Evidence persistence and recovery contract | Vision, Application, Validation | Evidence semantic interpretation |
| Android client presentation and local lifecycle (future) | Android Platform | Future client-facing application contract | Future application-facing gateway | Windows MT5 process control, current core policy |
| Build, dependency lock, packaging and CI mechanics | Engineering | Reproducible build and quality pipeline | All workstreams | Feature/domain business behavior |
| Composition root and concrete dependency wiring | Engineering | Application bootstrap contract/configuration | Runtime application | Service locator or hidden global access |
| Architecture rules and dependency graph enforcement tooling | Engineering | Machine-checkable architecture policy | All production packages, Validation | Owning the feature code being checked |
| Contract, architecture, integration and system test harnesses | Validation | Reusable test fixtures and independent verification evidence | All workstreams | Production implementation and private test hooks |
| Release qualification and independent evaluation | Validation | Acceptance report and release evidence | Engineering governance, all owners | Waiving product safety or changing acceptance criteria unilaterally |

### Ownership caveat

The term **Application** in a consumer column denotes an application-facing workflow/composition role only; it does not name an approved workstream, branch, package, or independent owner. Under ADR-PH01-002, MT5 Interaction owns sensitive UI use-case orchestration and Engineering owns composition-root mechanisms. Do not create a generic Application package to satisfy these references.

The table deliberately separates semantic ownership from implementation ownership. For example, Vision owns the meaning and provenance of a visual observation; Data Storage owns how that observation is transactionally persisted. Neither may redefine the other's responsibility.

## 4. Preliminary dependency allowlist

The following edges are candidate dependencies, not blanket permission to create imports. Each edge must be justified by an actual use case and implemented through a public contract.

| Consumer | Producer / contract owner | Allowed reason | Required boundary |
|---|---|---|---|
| Vision | Windows Platform | Receive captured frame and capture metadata | Capture port; no Windows library import |
| Chart Engine | Vision | Consume OCR/visual observation and provenance | Observation contract |
| Chart Engine | Windows Platform | Consume display geometry metadata only where required | Display geometry port; no native API import |
| Intelligence | Vision | Interpret validated visual observations | Observation contract |
| Intelligence | Chart Engine | Interpret chart identity, region and viewport context | Chart-context contract |
| MT5 Tools | Intelligence | Use descriptive analysis and uncertainty to propose suitable tools | Analysis-result contract |
| MT5 Tools | Chart Engine | Use chart geometry/viewport to define drawing specifications | Geometry contract |
| MT5 Interaction | MT5 Tools | Execute an approved tool specification through a controlled workflow | Tool proposal/lifecycle contract |
| MT5 Interaction | Chart Engine | Validate coordinate transform freshness and chart context | Geometry/viewport contract |
| MT5 Interaction | Windows Platform | Perform narrow, authorized desktop primitives and observe target identity | Capability ports only |
| Sensitive visual UI use-case orchestration | MT5 Interaction | Authorized workflow, approval, execution coordination and post-action verification contracts | Composition root, MT5 Tools, Windows Platform adapters | Domain analysis, OS implementation details, database internals |
| Composition root and runtime wiring | Engineering | Explicit dependency construction, configuration validation and lifecycle bootstrap | Runtime application | Domain policy and feature use-case decisions |
| Persistence adapter integration | Data Storage | Concrete implementations of domain-owned repository ports | Composition root and owning domain ports | Ownership of domain repository semantics; direct control of use-case workflow |
| Composition root | All selected adapters and application services | Construct and wire runtime graph | Explicit constructor injection |
| Validation | Public contracts of all workstreams | Verify behavior and compatibility | Public test seams; no production dependency on tests |
| Android Platform (future) | Approved application-facing gateway | Future remote/client use cases | Authenticated, versioned client API; no desktop internals |

No dependency is implied between every pair. In particular, Intelligence must not call Vision's OCR engine; MT5 Tools must not inject mouse events; Windows Platform must not make chart decisions; Data Storage must not own domain decisions; Validation must not be imported by production code.

## 5. Forbidden dependency matrix

| Source | Forbidden target / behavior | Why |
|---|---|---|
| Domain packages | OS, windowing, input, OCR vendor, SQLite or GUI automation libraries | Prevent infrastructure leakage |
| Vision | Intelligence decision internals, MT5 Tools, Interaction | Perception must remain independently testable |
| Chart Engine | Native mouse/keyboard implementation, OCR engine internals, database internals | Geometry is not execution or persistence |
| Intelligence | Windows APIs, input injection, database implementation, MT5 Tools private internals | Analysis must remain descriptive and side-effect free |
| MT5 Tools | Direct OS input, direct database access, private chart-engine imports | Tool specification must not perform UI side effects |
| MT5 Interaction | Direct imports of concrete Windows APIs or private domain internals | Must use narrow ports and public contracts |
| Windows Platform | Domain decision modules, order/account operations | Adapter provides primitives only |
| Data Storage | Vision/Intelligence/MT5 Tools/Interaction implementation modules | Persistence must not become a hidden orchestrator |
| Android Platform | Windows runtime, local MT5 process/window internals | Future client must remain platform independent |
| Engineering infrastructure | Domain decisions and safety policy reinterpretation | Infrastructure cannot redefine product semantics |
| Production code | Validation/test modules | Avoid test-to-production coupling |
| Any package | Another package's private module, mutable singleton, undocumented event or service locator | Prevent hidden coupling |

## 6. Contract registry — required minimum

Before implementation, each cross-boundary contract must be recorded in a registry with:

- Stable contract identifier and semantic owner.
- Consumer list and approved use cases.
- Input/output types, units, schema, limits, and invariants.
- Typed failure modes, retryability, and fail-closed behavior.
- Mutability, ownership, lifecycle, and data retention.
- Authorization and trust-boundary requirements.
- Timeout, cancellation, ordering, concurrency, and resource lifecycle.
- Compatibility/versioning and deprecation policy.
- Contract tests and adapter conformance tests.
- Traceability to requirement IDs and acceptance criteria.

No generic shared DTO package is assumed. The semantic owner maintains the contract. A shared contract module may be introduced only after proving multiple consumers need the same stable semantics and an explicit owner is named.

## 7. Failure ownership and propagation

| Failure | Detection / first responder | Required system behavior | Accountable owner |
|---|---|---|---|
| Target process/window identity uncertain | Windows Platform adapter | Refuse capture-dependent sensitive action; report structured failure | Windows Platform |
| Capture unavailable or frame invalid | Windows Platform adapter | No downstream action based on invalid frame | Windows Platform |
| OCR confidence/provenance insufficient | Vision | Mark observation uncertain; downstream must abstain where required | Vision |
| Chart region/viewport stale or transform invalid | Chart Engine | Reject coordinate-dependent proposal/action | Chart Engine |
| Analysis ambiguous or low confidence | Intelligence | Return explicit uncertainty/abstention, not a forced classification | Intelligence |
| Tool catalog missing/unknown for installed MT5 build | MT5 Tools | Do not invent tool capability; abstain from unsupported proposal | MT5 Tools |
| Authorization missing or human approval absent | MT5 Interaction | Deny action; no fallback to unrestricted input | MT5 Interaction |
| UI action result cannot be verified | MT5 Interaction | Mark outcome unknown, stop dependent actions, preserve evidence | MT5 Interaction |
| Storage transaction/integrity failure | Data Storage | Fail persistence operation visibly; no false success; apply approved recovery policy | Data Storage |
| Composition/configuration invalid | Engineering / composition root | Refuse startup or affected capability activation | Engineering |
| Contract or acceptance test failure | Validation reports; feature owner fixes | Block acceptance; no test weakening | Owner of affected capability; Validation owns evidence |

Failure detection may occur in an adapter, but the semantic owner defines the contract behavior. System-wide safety invariants remain governed by the Engineering Constitution.

## 8. Required tests per boundary

Every public boundary must have, as applicable:

1. Contract tests for valid, invalid, boundary, and malformed inputs.
2. Output invariant and immutability tests.
3. Typed error and no-silent-failure tests.
4. Timeout and cancellation tests.
5. Concurrency and resource-lifecycle tests.
6. Adapter conformance tests.
7. Negative authorization and prohibited-operation tests.
8. Compatibility tests for supported contract versions.
9. Architecture tests proving import allowlist and forbidden-import rules.
10. Integration tests exercising the real boundary without bypassing it.

Property-based and mutation testing should be applied where they provide meaningful assurance. They are not substitutes for explicit acceptance tests.

## 9. Architecture gate and evidence checklist

A proposed capability cannot move to implementation until all applicable items are complete:

- [ ] Requirement and acceptance criteria have stable identifiers.
- [ ] One accountable owner is recorded.
- [ ] Responsibilities and explicit non-responsibilities are recorded.
- [ ] Producers and consumers are identified.
- [ ] Public contract and semantic owner are recorded.
- [ ] Allowed and forbidden dependencies are recorded.
- [ ] Data/resource ownership and lifecycle are recorded.
- [ ] Security, authorization and failure behavior are recorded.
- [ ] Contract, negative, architecture and integration tests are designed.
- [ ] Traceability to the Engineering Constitution is checked.
- [ ] Options and trade-offs are documented for any new abstraction or boundary.
- [ ] Required approval for implementation is obtained.

A checked list is evidence of process only when supported by reviewable artifacts and test results. It is not proof by itself.

## 10. Unresolved decisions — deliberately not guessed

The following require PH-00/PH-01 evidence:

1. Exact target modules and files to own each approved capability; responsibility-level ownership decisions are recorded in PH01_ARCHITECTURE_DECISIONS_AND_OWNERSHIP_RESOLUTION.md.
2. Whether proposed ownership rows should be split or combined based on actual cohesion and change patterns; MT5 Interaction owns sensitive UI use-case orchestration, Engineering owns composition-root mechanisms (ADR-PH01-002).
3. Exact package names and import roots.
4. Exact contract identifiers, Python types, serialization formats and versioning policy.
5. Runtime scheduling, threads/processes, and cancellation model for capture/OCR/UI.
6. Clock responsibility is resolved by ADR-PH01-003: each consumer owns any required narrow clock port or receives explicit time input; Engineering supplies adapters through composition; event producers own timestamp semantics. Exact type/precision/skew policy remains open.
7. Exact MT5 build and discovered native tool/indicator inventory.
8. Storage transaction boundaries, evidence byte format, retention and recovery targets.
9. Android client transport, identity, authorization, synchronization and offline behavior for its future phase.
10. Exact branch protections, CODEOWNERS and PR integration topology.

Do not turn these unknowns into assumptions. Record evidence, alternatives, trade-offs, and acceptance criteria before deciding.

## 11. Next required artifact

After requirements traceability and architecture review, create a machine-readable dependency policy (for example, an import-boundary configuration) and architecture tests that enforce the approved graph. The configuration must be derived from the approved target package tree; do not invent package paths before ownership and contracts are settled.

The next design review must validate every proposed row and edge against the approved product requirements and the 41-section Engineering Constitution. No implementation, merge, or branch-protection mutation is authorized by this matrix.
