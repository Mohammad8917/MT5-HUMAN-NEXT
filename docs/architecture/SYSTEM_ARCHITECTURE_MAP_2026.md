# MT5-HUMAN-NEXT — System Architecture Map 2026

**Status:** Architecture proposal — approved principle, domain mapping pending implementation-level validation  
**Date:** 2026-12-16  
**Repository:** `Mohammad8917/MT5-HUMAN-NEXT`  
**Branch:** `docs/engineering-constitution-2026`  
**Governing decision:** `docs/architecture/ARCHITECTURE_DECISION_001_RESPONSIBILITY_DEPENDENCIES_CONTRACTS.md`  
**Governing constitution:** `docs/ENGINEERING_CONSTITUTION_2026.md`

> This is an independent target architecture map, not evidence that these components, packages, interfaces, or capabilities already exist. Each boundary must be validated against approved product requirements, explicit contracts, and acceptance tests before implementation.

## 1. Architectural objectives

The system shall be designed as a modular, testable application with explicit domain boundaries and controlled adapters. A modular monolith is the default deployment shape. Separate processes, services, repositories, or network protocols require measured justification and an approved architecture decision.

The architecture must preserve the current product constraints:

- Visual-only observation and interaction with the MT5 desktop application.
- No MT5 Python API, MQL5 bridge, external market-data feed, or external chart-data source in the current core.
- No automated order execution in the current release: `automated_order_execution = false`.
- Human approval remains mandatory for sensitive UI interactions.
- Order-placement and account-changing actions remain prohibited in the current release.
- Future automated trading, Android client, messaging, email, and account-recovery capabilities remain future scope and are not enabled by this map.

## 2. System context and trust boundaries

The system observes a user-controlled Windows desktop and the MT5 application through approved visual and desktop mechanisms. The operating system, MT5 process/window, screen content, OCR output, and user input are external or untrusted inputs to the application.

The application must establish and continuously validate the target process/window identity before sensitive interaction. Visual interpretation is uncertain evidence, not authoritative market data. Uncertain identity, stale coordinates, invalid evidence, missing authorization, or ambiguous state must result in abstention.

Trust boundaries:

1. **External desktop boundary:** OS, desktop session, window manager, MT5 process/window, display geometry, and captured pixels.
2. **Perception boundary:** image preprocessing and OCR convert pixels into uncertain, provenance-bearing observations.
3. **Domain decision boundary:** chart interpretation and tool planning consume validated observations and produce descriptive results or proposals, not direct UI side effects.
4. **Authorization boundary:** policy and human confirmation decide whether a proposed UI action is permitted.
5. **Execution boundary:** platform adapters perform only explicitly authorized, allowlisted visual UI actions and verify the resulting state.
6. **Persistence boundary:** storage adapters persist validated records and evidence according to lifecycle, integrity, and retention policies.
7. **Future client boundary:** Android, if approved in a future phase, communicates through a documented application-facing contract; it does not directly control the Windows MT5 runtime.

## 3. Logical architecture layers

The following layers describe dependency and responsibility, not mandatory deployment units.

| Layer | Responsibility | Must not own |
|---|---|---|
| Domain | Product concepts, invariants, domain decisions, domain policies | OS APIs, SQLite, GUI automation libraries |
| Application-facing coordination (logical role only; not a standalone workstream/package) | Use-case sequencing only where assigned to an approved semantic owner; sensitive MT5 UI workflows belong to MT5 Interaction | A generic Application package/workstream, platform mechanics, persistence implementation |
| Contracts / Ports | Stable typed boundaries, input/output semantics, error contracts | Business workflows or infrastructure implementations |
| Adapters | OS, MT5 desktop, OCR engine, database, and other external integrations | Domain policy or hidden cross-domain decisions |
| Composition root | Explicit construction and dependency wiring | Domain logic, business decisions, global service locator |
| Validation | Independent evidence that boundaries and behaviors satisfy requirements | Production ownership of the feature being tested |

A separate shared-kernel package is not assumed. Contracts should normally be owned by the domain that defines the semantics. A contract may be moved to a narrowly scoped shared location only when multiple consumers genuinely require the same stable concept and ownership remains explicit.

## 4. Preliminary classification of the ten existing Git branches

A Git branch is a workstream, not automatically a bounded context, package, service, or deployment unit.

| Existing branch | Preliminary architectural role | Primary ownership | Explicit non-ownership |
|---|---|---|---|
| `feature/vision` | Domain capability: visual perception | Image normalization, OCR integration boundary, visual observations, confidence and provenance | Chart strategy, UI execution, persistence implementation |
| `feature/intelligence` | Domain capability: Level 4 chart interpretation | Descriptive chart-state interpretation; market structure and versioned BOS/CHoCH/liquidity/OB/FVG rules; MTF synthesis; confluence/conflict; uncertainty and abstention | Pixel capture, native UI control, MT5 catalog internals, order execution |
| `feature/chart-engine` | Domain capability: chart geometry | Chart regions, viewport model, price/time-to-pixel transforms, coordinate validity | Mouse injection, OCR engine, trading decisions |
| `feature/mt5-tools` | Domain capability: native chart-tool and indicator lifecycle | Runtime tool catalog semantics, suitability, Level 4 structure/zone overlays, verified volume/auction tool availability, drawing/indicator specifications and ownership model | Desktop input mechanics, generic chart geometry implementation, market-structure interpretation |
| `feature/mt5-interaction` | Domain-owned interaction capability and sensitive application-facing workflow boundary | Authorized interaction workflows, allowlist enforcement, human-confirmation coordination, post-action verification | Windows API implementation, chart interpretation, generic application framework |
| `feature/windows-platform` | Platform adapter | Windows process/window identity, focus, capture and input primitives, DPI/display mechanics | Domain policy, chart analysis, tool selection |
| `feature/android-platform` | Future platform/client adapter | Future Android client lifecycle and application-facing integration | Direct MT5 desktop control, current-release core behavior |
| `feature/data-storage` | Infrastructure adapter | Database schema/migrations, repositories, transactions, evidence storage, backup/restore and retention | Domain decisions and workflow orchestration |
| `feature/engineering` | Engineering infrastructure and composition | Build, packaging, dependency management, CI, developer tooling, composition-root wiring and architecture enforcement | Product-domain behavior or sole ownership of cross-cutting runtime safety |
| `feature/validation` | Cross-cutting verification | Contract, architecture, integration, system, release and independent evaluation tests | Production implementation ownership |

This classification is preliminary. It must be refined against approved requirements, actual MT5/Windows runtime constraints, and architecture evidence during PH-00/PH-01. A branch may contain multiple packages only where each package has a cohesive responsibility and explicit owner.

## 5. Capability flow — conceptual

The expected high-level information flow is:

1. Windows platform adapter establishes target process/window identity and captures the approved visual surface.
2. Vision transforms captured pixels into structured observations with confidence, timestamp, and evidence provenance.
3. Chart engine establishes chart-region and viewport geometry and provides validated coordinate transforms.
4. Intelligence consumes observations and chart context to produce descriptive chart-state results with uncertainty.
5. MT5 tools consumes chart context and analysis results to propose appropriate native drawing/indicator specifications.
6. MT5 Interaction workflow checks policy, freshness, target identity, allowlist, and required human approval before any permitted UI action.
7. Windows adapter performs the authorized primitive; the workflow verifies the observed result.
8. Data-storage adapters persist records and evidence through owned repository contracts.
9. Validation independently tests each contract and the complete permitted workflow.

This is not a requirement that every flow call every domain. Use-case-specific orchestration must avoid unnecessary dependencies.

## 6. Dependency direction and allowed relationships

The intended dependency direction is inward toward domain semantics and outward through ports:

- Domain modules must not import platform or infrastructure implementations.
- Use-case orchestration owned by MT5 Interaction may depend on approved domain contracts and narrow ports, but not on concrete OS/database/OCR implementations. This is a responsibility within the existing workstream, not authorization for a generic Application package.
- Adapters implement ports and may depend on the relevant external libraries.
- The composition root is the only place that wires concrete implementations together.
- Validation may depend on public contracts and test fixtures; production packages must not depend on test code.
- Platform adapters must not call domain internals through private imports.
- No module may import another module's private implementation to bypass its public contract.

Preliminary allowed collaboration paths:

| Consumer | May consume | Must not reach into |
|---|---|---|
| Vision | capture contract, image primitives, its own domain types | Windows internals, storage internals |
| Chart engine | validated visual observations and chart identity contracts | OCR engine internals, mouse/keyboard implementation |
| Intelligence | public vision observations and chart-context contracts | screen capture, database implementation, UI controls |
| MT5 tools | public chart context and analysis result contracts | OCR internals, Windows API, database internals |
| MT5 interaction | approved action specifications, authorization/policy contracts, platform ports, verification observations | domain private internals, raw OS APIs |
| Windows platform | platform ports and OS libraries | domain decision logic |
| Data storage | persistence ports/contracts and database libraries | chart analysis and interaction workflows |
| Android platform (future) | approved application-facing API/contracts | Windows runtime and MT5 process internals |
| Engineering | build/configuration and composition wiring contracts | product-domain decisions |
| Validation | public contracts and supported test seams | private production state or test-only production hooks |

These relationships are constraints to validate, not permission to create direct imports between all listed branches. Where a dependency is not needed, it must not be added.

## 7. Data and contract ownership

No generic shared DTO bucket is permitted. The semantic producer owns the contract and its invariants.

Preliminary ownership:

- Visual observation, OCR provenance, and confidence: Vision.
- Chart identity, viewport, geometry, and coordinate-transform semantics: Chart Engine.
- Descriptive chart-state result and uncertainty: Intelligence.
- Native tool catalog entries, drawing/indicator specifications, and lifecycle semantics: MT5 Tools.
- Authorized interaction request/result and confirmation lifecycle: MT5 Interaction.
- OS/window/capture/input implementation details: Windows Platform.
- Persistence schema and repository implementation: Data Storage.
- Future Android presentation/session details: Android Platform.
- Build, packaging, CI, composition configuration: Engineering.
- Test harnesses and independent acceptance evidence: Validation.

Persistence owns storage representation and migrations, not the meaning or business validity of domain records. Domain owners define semantic schemas; persistence maps them to storage.

## 8. Safety ownership and enforcement

Safety is a system invariant, not a feature branch's optional responsibility.

- The governing constitution defines system-wide prohibited behavior and non-negotiable safety invariants.
- The interaction/application boundary enforces authorization, human confirmation, action allowlisting, target identity, freshness, and fail-closed behavior before execution.
- Windows adapters enforce narrow primitive capabilities and must not expose unrestricted input operations to domain code.
- Domain producers must label uncertainty and must not turn low-confidence observations into executable commands.
- Storage preserves auditable evidence and authorization outcomes according to the approved retention policy.
- Validation tests prohibited actions, unauthorized paths, stale evidence, ambiguous state, and failure handling.
- No branch may independently weaken or reinterpret the system-wide safety invariant.

The current release must not expose or execute order placement, modification, closure, one-click trading, or equivalent account-changing actions.

## 9. Cross-cutting concerns

Cross-cutting concerns require one policy owner and explicit enforcement points, not duplicate implementations.

| Concern | Policy / semantic owner | Enforcement locations |
|---|---|---|
| Product safety invariants | Engineering Constitution / approved architecture governance | MT5 Interaction boundary, narrow platform adapter, domain validation, tests |
| Authorization and human confirmation | MT5 Interaction | MT5 Interaction workflow and Windows adapter capability boundary |
| Time and clock semantics | Event producer owns timestamp meaning; each consumer owns any required narrow clock port; Engineering supplies adapters through composition | Capture, observation, persistence, diagnostics |
| Logging and correlation | Engineering standards; per-domain event ownership | Application, adapters, storage |
| Configuration validation | Engineering owns configuration mechanism; domain owners own their settings semantics | Composition root and owning module |
| Resource lifecycle and cancellation | Component owner for each resource; application owns orchestration | Capture, OCR, database, interaction workflows |
| Privacy and retention | Constitution plus data governance decision | Capture, logs, storage, export |
| Error taxonomy | Contract owner for each boundary | Producer and consumer at each boundary |

Do not create a global utility package for unrelated cross-cutting helpers. Shared mechanisms require a demonstrated common semantic contract.

## 10. Composition and runtime topology

The default target is one application process with explicit composition:

- Domain packages remain importable and independently testable.
- MT5 Interaction owns sensitive UI use cases and their workflow orchestration. Engineering owns composition-root construction and dependency wiring; no generic Application package/workstream is approved (ADR-PH01-002).
- Adapters are selected and wired in one composition root.
- Runtime resources have explicit owners and deterministic shutdown.
- No module uses hidden global mutable state or a service locator.
- Concurrency boundaries, thread-safety assumptions, timeout and cancellation behavior are documented per port.
- Process isolation is considered only where reliability, security, vendor-library constraints, or measured performance justify it.

## 11. Architecture verification gates

Before a boundary is considered implemented, evidence must include, as applicable:

1. Import-graph test proving permitted dependency direction and absence of cycles.
2. Contract tests for valid and invalid inputs, outputs, and errors.
3. Tests proving fail-closed behavior and prohibited-action denial.
4. Tests for timeout, cancellation, concurrency, and resource cleanup.
5. Adapter conformance tests against the port contract.
6. Integration tests for real boundary interactions.
7. Evidence that no private implementation import or duplicate capability owner exists.
8. Build/package tests proving the intended package boundaries can be installed and used.
9. Review against the governing 40-section Engineering Constitution.

A green unit-test suite alone does not establish architectural conformance.

## 12. Open decisions — must be resolved before implementation

The following are intentionally not guessed:

- Exact package/module tree and import roots.
- Exact composition-root location and package mapping remain open. Responsibility split is resolved by ADR-PH01-002: MT5 Interaction owns sensitive UI use-case orchestration; Engineering owns composition-root mechanisms.
- Exact clock contract type, precision, serialization and skew policy remain open. Responsibility split is resolved by ADR-PH01-003: Each consumer owns any required narrow clock port or receives explicit time input; Engineering supplies adapters through composition; event producers own timestamp semantics.
- Exact public contract types and versioning strategy.
- Runtime threading/process model for capture, OCR, and UI interaction.
- Actual installed MT5 build's native tool/indicator inventory.
- Windows adapter capabilities available on the supported OS versions.
- Android transport, authentication, and synchronization protocol for its future phase.
- Evidence byte-storage policy, retention, backup, and recovery requirements.
- Final branch-to-package mapping and PR/integration topology.

Each open decision requires requirements, evidence, options, trade-offs, acceptance criteria, and an approved decision record before it can become an implementation constraint.

## 13. Required next step

Conduct a requirements-backed responsibility matrix for the ten workstreams. For every proposed capability, identify one owner, consumers, public contract, allowed imports, forbidden imports, failure behavior, and tests. Then produce the dependency graph and branch integration sequence.

No package creation, branch protection change, PR merge, or implementation is authorized by this architecture map. Those actions require their own explicit approval and the governing repository workflow.
