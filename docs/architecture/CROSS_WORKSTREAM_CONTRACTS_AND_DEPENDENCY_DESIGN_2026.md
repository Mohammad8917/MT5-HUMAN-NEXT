# MT5-HUMAN-NEXT — Cross-Workstream Contract and Dependency Design

**Status:** Proposed contract design — not implementation authorization  
**Date:** 2026-12-16  
**Repository:** `Mohammad8917/MT5-HUMAN-NEXT`  
**Working branch:** `docs/engineering-constitution-2026`  
**Prerequisite register:** `docs/requirements/PH00_BASELINE_AND_PRODUCT_CAPABILITY_REGISTER.md`  
**Governing architecture:** `docs/architecture/ARCHITECTURE_DECISION_001_RESPONSIBILITY_DEPENDENCIES_CONTRACTS.md`

> This document defines semantic boundaries and contract obligations. It intentionally does not define Python classes, functions, package paths, serialized schemas, or UI automation sequences. Those require PH-01 acceptance criteria and target-environment evidence. A contract ID is a design identity, not proof that an API exists.

## 1. Purpose and design rules

This document answers, for each cross-workstream boundary:

- Who owns the meaning of the information or decision?
- Which workstream provides it, and which workstream consumes it?
- What is the minimum information that must cross the boundary?
- Which preconditions and invariants must hold?
- How are uncertainty, stale state, and failure represented?
- Who owns mutable state and resource lifecycle?
- Which tests must prove the boundary?

Mandatory rules:

1. One accountable semantic owner per contract.
2. Consumers use only the published contract; private implementation details never cross a boundary.
3. A consumer must not gain write authority merely because it can read a producer's data.
4. Evidence and derived interpretation remain distinguishable; a consumer must not silently upgrade an inference into a fact.
5. Every time-sensitive result carries enough freshness/provenance information for the consumer to reject stale data.
6. Every boundary defines failure outcomes; missing, malformed, contradictory, stale, or unknown data must never be treated as success.
7. No generic event bus, shared DTO bucket, global state store, or service locator is implied.
8. The runtime information flow and compile-time dependency direction are related but are not interchangeable. The graph in section 5 explicitly labels the consumer-to-provider dependency direction.
9. The current safety invariants in the PH-00 register apply to every contract and every adapter.
10. No contract may expose an order/account-changing capability in the current product phase.

## 2. Contract ownership model

Two different kinds of ownership must not be conflated:

- **Semantic owner:** defines what the information means, its invariants, and when it is valid.
- **Implementation owner:** implements a platform or infrastructure adapter that fulfills a port.

For example, Vision owns the meaning and provenance of a visual observation; a storage adapter may persist it but cannot redefine its confidence or semantic meaning. Likewise, Windows Platform owns the mechanics of capturing pixels, while Vision owns the interpretation of those pixels.

Where a repository port's exact owner is not yet established, this document marks it as an open decision rather than assigning it by convenience.

## 3. Contract catalogue

### CT-WIN-001 — Target process and window identity

- **Semantic/implementation owner:** `feature/windows-platform`.
- **Consumers:** `feature/mt5-interaction`; capture workflow in `feature/windows-platform`; diagnostics as approved.
- **Purpose:** identify the intended MT5 process and top-level window and report whether that identity is currently verifiable.
- **Minimum information:** executable identity, process identity, window identity, observed title, window/display state, observation time, and explicit verification status. Exact fields and platform representation remain PH-01 decisions.
- **Preconditions:** inspection is performed against the supported Windows desktop session; identity evidence is collected from authoritative OS process/window mechanisms.
- **Invariants:** a title match alone is insufficient identity proof; reused PID/HWND, process restart, inaccessible window, or conflicting evidence invalidates the identity; unknown is distinct from false.
- **Failure outcomes:** not found, ambiguous, inaccessible, exited/replaced, unsupported environment, or identity unknown. No sensitive interaction may proceed on these outcomes.
- **State/lifecycle:** Windows Platform owns native handles and process/window observations; handles are not leaked to domain consumers as unrestricted capabilities.
- **Required tests:** same-title decoy, process restart, stale handle, PID/HWND reuse, inaccessible window, focus change, and unsupported desktop session.

### CT-WIN-002 — Visual capture frame

- **Semantic owner:** `feature/windows-platform` owns the capture request/result contract, including frame identity, capture time, display context, validity and capture failure semantics.
- **Implementation owner:** `feature/windows-platform` owns the capture adapter.
- **Consumer requirement owner:** `feature/vision` defines the image-quality and perception-input requirements applied after receiving a valid frame; this does not transfer ownership of the desktop capture contract to Vision.
- **Consumers:** `feature/vision`; `feature/mt5-interaction` for fresh pre/post-action capture required by CT-INT-003; approved diagnostics/evidence persistence workflow.
- **Minimum information:** pixel payload or bounded frame reference, dimensions, pixel format/color interpretation, capture timestamp, source window identity reference, display/DPI context where relevant, and capture validity.
- **Preconditions:** CT-WIN-001 identity is valid for the capture; the capture surface and pixel format are supported.
- **Invariants:** a frame must be immutable after publication; timestamp and source identity must describe the actual captured frame; invalid or partial capture must be explicitly marked; frame lifetime and byte ownership must be bounded.
- **Failure outcomes:** capture unavailable, unsupported format, empty/partial frame, source changed during capture, timeout, cancellation, or resource exhaustion. Invalid frames are not passed as valid observations.
- **State/lifecycle:** capture buffers are owned by the capture implementation until transferred under a documented immutable/owned-buffer rule; bounded queues and deterministic release are required.
- **Required tests:** invalid dimensions, partial capture, source change during capture, buffer mutation, timeout, cancellation, backpressure, memory bounds, and shutdown.

### CT-WIN-003 — Display geometry and narrow desktop capabilities

- **Semantic owner:** `feature/windows-platform` for OS display geometry and primitive capability semantics.
- **Consumers:** `feature/chart-engine` for display geometry metadata; `feature/mt5-interaction` for explicitly authorized input primitives.
- **Minimum information:** display bounds, scaling/DPI context, coordinate-space identity, and the availability/constraints of narrowly scoped desktop capability identifiers and bounded input primitives. This contract carries no human-approval state or Interaction policy authority. Exact primitive set, units and coordinate conventions must be selected and documented in PH-01.
- **Invariants:** coordinate spaces must be named and never implicitly mixed; a display geometry change invalidates dependent transforms; consumers must not receive unrestricted native handles or unrestricted input authority.
- **Failure outcomes:** geometry unavailable, scaling unknown, display changed, capability unavailable, focus lost, or input primitive failed.
- **State/lifecycle:** Windows Platform owns native display/session resources; Interaction owns authorization and action sequencing.
- **Required tests:** multiple displays, DPI scaling, resolution change, display rotation where supported, session lock/unlock, focus loss, and unavailable capability.

### CT-VIS-001 — OCR and visual token observations

- **Semantic owner:** `feature/vision`.
- **Consumers:** `feature/chart-engine`, `feature/intelligence`, and approved diagnostic workflows.
- **Minimum information:** extracted text or visual token, region/bounding geometry, confidence, engine/model/version provenance, source-frame reference, and observation timestamp.
- **Preconditions:** input frame is valid under CT-WIN-002 and image quality checks have completed.
- **Invariants:** OCR output is an observation, not authoritative truth; confidence is not silently discarded; token geometry refers to the source frame coordinate space; unsupported language or low-quality input is reported explicitly.
- **Failure outcomes:** no text, low confidence, malformed output, engine unavailable, unsupported language, timeout, or contradictory observations.
- **State/lifecycle:** Vision owns preprocessing/OCR resources and result semantics; output observations are immutable.
- **Required tests:** empty/noisy/blurred images, overlapping text, low confidence, engine failure, malformed engine output, language mismatch, and bounding-box coordinate consistency.

### CT-VIS-002 — Visual observation and evidence provenance

- **Semantic owner:** `feature/vision`.
- **Consumers:** `feature/chart-engine`, `feature/intelligence`, `feature/mt5-interaction` for post-action verification, and persistence through an approved repository boundary.
- **Minimum information:** source-frame reference, observation kind, extracted values, confidence/quality, timestamp, coordinate-space identity, provenance, and explicit validity/uncertainty.
- **Invariants:** raw evidence, extracted observation, and interpreted conclusion remain separate; observations are immutable; every derived observation remains traceable to its source; no consumer may infer freshness from object existence alone.
- **Failure outcomes:** missing provenance, invalid source, conflicting observations, stale observation, or insufficient quality.
- **State/lifecycle:** Vision owns semantic observation records and their repository-port semantics when persistence is required; Data Storage owns the concrete persistence adapter, database representation, migrations, and retention mechanism. Each domain semantic owner owns its own repository port; no universal storage-owned repository port is implied (ADR-PH01-001).
- **Required tests:** provenance loss, source mismatch, stale timestamp, conflicting values, immutable nested data, and serialization round-trip without semantic loss.

### CT-CHART-001 — Chart identity and region context

- **Semantic owner:** `feature/chart-engine`.
- **Consumers:** `feature/intelligence`, `feature/mt5-tools`, `feature/mt5-interaction`.
- **Inputs:** CT-VIS-001/002 observations and relevant validated window/display context.
- **Minimum information:** chart identity claims (including symbol/timeframe only when evidenced), chart-region bounds, source evidence references, confidence/uncertainty, coordinate-space identity, and observation time.
- **Invariants:** unknown symbol/timeframe remains unknown; conflicting sources are represented as conflict rather than silently resolved; region coordinates are tied to a specific frame/display context; multiple visible charts must not be conflated.
- **Failure outcomes:** chart not found, multiple candidates, identity conflict, region ambiguity, stale frame, or insufficient evidence.
- **State/lifecycle:** Chart Engine owns chart-context semantics; it does not own OCR internals or native input.
- **Required tests:** missing symbol/timeframe, conflicting title/OCR, multiple charts, partial chart visibility, invalid region, and source-frame mismatch.

### CT-CHART-002 — Viewport, geometry, and coordinate transform

- **Semantic owner:** `feature/chart-engine`.
- **Consumers:** `feature/mt5-tools` for drawing specifications; `feature/mt5-interaction` for pre-action validation.
- **Minimum information:** chart context identity, viewport/scale representation, transform definition, coordinate-space identity, anchor/evidence references, validity interval or generation, and invalidation reason.
- **Invariants:** transforms are valid only for the exact chart/window/display state from which they were derived; zoom, scroll, resize, DPI, chart switch, timeframe/symbol change, layout change, or source-frame replacement invalidates dependent mappings unless revalidated; no extrapolation beyond validated anchors without an approved error model.
- **Failure outcomes:** insufficient anchors, degenerate transform, stale generation, unsupported chart scale, geometry conflict, or unbounded mapping uncertainty.
- **State/lifecycle:** Chart Engine owns transform state and invalidation; Interaction must re-check validity immediately before any coordinate-dependent action.
- **Required tests:** zoom/scroll/resize/DPI changes, symbol/timeframe switch, chart reposition, stale generation, anchor loss, and numerical boundary behavior.

### CT-INTEL-001 — Descriptive chart-state result

- **Semantic owner:** `feature/intelligence`.
- **Consumers:** `feature/mt5-tools`; approved presentation/diagnostics.
- **Inputs:** validated CT-VIS-002 observations and CT-CHART-001/002 context.
- **Minimum information:** descriptive state labels, evidence references, per-claim confidence/uncertainty, unsupported/ambiguous state, and analysis provenance.
- **Invariants:** output is descriptive, not a buy/sell recommendation; uncertainty and abstention are first-class outcomes; no action command or account operation is emitted; every claim is traceable to evidence.
- **Failure outcomes:** insufficient evidence, contradictory signals, unsupported chart layout, out-of-distribution input, or analysis failure.
- **State/lifecycle:** Intelligence owns interpretation and confidence semantics; it does not own chart capture, tool execution, or persistence.
- **Required tests:** labeled evaluation corpus, false-confidence cases, conflicting evidence, unseen layouts, low-quality observations, and prohibition of recommendation/order outputs.

### CT-INTEL-002 — Level 4 market-structure events and zones

- **Semantic owner:** `feature/intelligence`.
- **Consumers:** `feature/mt5-tools`, `feature/validation`.
- **Inputs:** validated CT-VIS-002 observations and CT-CHART-001/002 context.
- **Minimum information:** versioned rule identity; confirmed/provisional swing references; BOS/CHoCH event state; visible liquidity reference/sweep candidates; OB/FVG zone candidates; dealing-range and Premium/Discount boundaries; timeframe; exact anchors; source evidence; confidence/uncertainty; invalidation and expiry.
- **Invariants:** no look-ahead; wick-only and close-confirmed events remain distinct; candidate zones do not imply institutional orders; no unseen data; no trading recommendation; insufficient precision/evidence produces abstention.
- **Failure outcomes:** ambiguous structure, unreadable axis, insufficient candles, conflicting evidence, invalid anchors, unsupported chart layout or rule-version mismatch.
- **State/lifecycle:** Intelligence owns rule semantics and versioning; Chart Engine owns geometry; MT5 Tools consumes proposals, not raw private analysis state.
- **Required tests:** no-look-ahead, rule boundary, false break, overlapping zones, mitigation/invalidation, precision and OOD cases.

### CT-INTEL-003 — Multi-timeframe analysis synthesis

- **Semantic owner:** `feature/intelligence`.
- **Consumers:** `feature/mt5-tools`, approved presentation/diagnostics, `feature/validation`.
- **Inputs:** independently validated CT-VIS-002 and CT-CHART-001/002 evidence for each timeframe.
- **Minimum information:** timeframe set and roles; per-timeframe chart identity and evidence IDs; independent structural result; capture/freshness metadata; alignment/conflict/missing state; synthesis rule version and abstention reason.
- **Invariants:** each timeframe is interpreted independently before synthesis; no universal hard-coded timeframe set; no forced agreement; stale/mismatched observations are rejected; no unseen candles or external data.
- **Failure outcomes:** missing timeframe, symbol mismatch, stale evidence, incomparable viewport or unresolved conflict.
- **State/lifecycle:** Intelligence owns synthesis semantics; Chart Engine owns chart/viewport validity; capture and UI switching remain in their existing owners.
- **Required tests:** aligned, contradictory, partial, missing, stale, delayed, reordered and viewport-invalidated timeframe evidence.

### CT-INTEL-004 — Evidence confluence and conflict result

- **Semantic owner:** `feature/intelligence`.
- **Consumers:** `feature/mt5-tools`, approved presentation/diagnostics, `feature/validation`.
- **Inputs:** CT-INTEL-001/002/003 and their provenance-linked observations.
- **Minimum information:** claim under evaluation; supporting/opposing/missing evidence; correlation groups; alternative interpretations; per-claim uncertainty; calibration status; abstention reason.
- **Invariants:** correlated evidence is not double-counted; no naïve majority vote; no uncalibrated probability or arbitrary score; conflicts remain visible.
- **Failure outcomes:** evidence dependency unknown, contradictory claims, missing provenance or unapproved score definition.
- **State/lifecycle:** Intelligence owns semantic synthesis; consumers receive immutable/versioned results and cannot mutate source evidence.
- **Required tests:** correlated indicators, contradictory timeframes, duplicate observations, alternative interpretations and no-conclusion cases.

### CT-TOOLS-001 — Native tool and indicator capability catalogue

- **Semantic owner:** `feature/mt5-tools`.
- **Implementation collaboration:** Windows Platform may provide generic UI observation primitives; MT5 Tools owns MT5-specific meaning, catalog records, and provenance.
- **Consumers:** `feature/mt5-tools` selection logic, `feature/mt5-interaction`, and `feature/validation`. Intelligence supplies descriptive analysis to MT5 Tools through CT-INTEL-001; it does not consume the MT5-specific catalog. Any future catalog-summary consumer requires a concrete CAP/use case and a separately authorized dependency edge.
- **Minimum information:** exact native tool/indicator identity as observed on the supported MT5 build, category, parameters/constraints where verified, supported operations, limitations, build provenance, and verification status.
- **Invariants:** no catalog item is declared available without evidence from the target build; unknown parameters/operations remain unknown; generic desktop primitives do not imply MT5 capability; catalog version/build compatibility is explicit.
- **Failure outcomes:** incomplete inventory, ambiguous item identity, unsupported build, inaccessible menu/dialog, or undocumented parameter.
- **State/lifecycle:** MT5 Tools owns semantic catalog versioning; evidence source and build provenance are retained.
- **Required tests:** real-build inventory comparison, missing/renamed item, unsupported parameter, ambiguous menu entry, and catalog/build mismatch.

### CT-TOOLS-002 — Drawing/indicator proposal and managed-object identity

- **Semantic owner:** `feature/mt5-tools`.
- **Consumers:** `feature/mt5-interaction`; persistence only through an approved repository boundary.
- **Inputs:** CT-INTEL-001, CT-CHART-001/002, and CT-TOOLS-001.
- **Minimum information:** proposed native tool/indicator identity, purpose, parameters, chart-context reference, geometry/anchor specification, rationale, confidence, object ownership marker/identity strategy, and required postconditions.
- **Invariants:** a proposal is not an executable authorization; unsupported tools or invalid geometry are rejected; only system-owned objects with verified identity may be edited or removed; user-created objects are protected; minimum-sufficient tool selection is preferred to chart clutter.
- **Failure outcomes:** unsupported tool, insufficient evidence, invalid anchors, stale geometry, ambiguous existing object, parameter mismatch, or ownership uncertainty.
- **State/lifecycle:** MT5 Tools owns tool specification and managed-object lifecycle semantics; Interaction owns execution, authorization and action-level postcondition verification under CT-INT-003.
- **Operation direction (single dependency direction):** (1) MT5 Tools produces the typed tool/indicator proposal and Interaction consumes it under DEP-008. (2) After an authorized UI action, Interaction submits only the relevant observed object/evidence facts to the MT5 Tools-owned reconciliation operation through the same public CT-TOOLS-002 boundary. (3) MT5 Tools applies its managed-object ownership/lifecycle rules and returns a reconciliation result to the requesting Interaction workflow. This is a request/response over the existing Interaction → MT5 Tools dependency; it does not authorize a callback, reverse import, event channel into Interaction internals, or a new reverse dependency.
- **Authority separation:** a CT-TOOLS-002 reconciliation result describes managed-object state only. It must never assert that the UI action itself succeeded, replace CT-INT-003 post-action verification, grant authorization, or permit a dependent action. Interaction remains the sole owner of action-level verification and stop/unknown decisions.
- **Still open before implementation:** exact typed proposal/reconciliation payloads, stable operation and object identifiers, ordering/generation checks, idempotency/replay handling, duplicate/out-of-order observations, error/unknown-result taxonomy and persistence semantics. These require explicit design decisions; this clarification does not approve their schemas.
- **Required tests:** unsupported proposal, parameter boundaries, duplicate detection, object identity loss, user-object protection, stale anchors, lifecycle reconciliation, duplicate/out-of-order reconciliation submissions, lost acknowledgement, repeated request, and proof that a Tools reconciliation result cannot satisfy CT-INT-003.

### CT-TOOLS-003 — Level 4 advanced overlay proposal and lifecycle

- **Semantic owner:** `feature/mt5-tools`.
- **Consumers:** `feature/mt5-interaction`, `feature/validation`.
- **Providers:** `feature/chart-engine` through CT-CHART-001/002; `feature/intelligence` through CT-INTEL-001/002/003/004.
- **Inputs:** CT-INTEL-001/002/003/004, CT-CHART-001/002 and CT-TOOLS-001.
- **Minimum information:** verified native object identity; analytical purpose; source CAP/evidence; timeframe; price/time anchors; style/color/visibility; ownership identity; freshness; expected postconditions; invalidation/expiry.
- **Invariants:** proposal is not authorization; unknown tools/anchors are rejected; geometry must be fresh; minimum sufficient overlays only; user-owned/ambiguous objects are protected; only approved UI interaction can mutate the chart.
- **Failure outcomes:** unsupported build/tool, stale geometry, ambiguous ownership, clutter, invalid analysis evidence or unverified postcondition.
- **State/lifecycle:** MT5 Tools owns tool meaning and managed-object identity; Chart Engine owns geometry; Interaction owns authorization/execution/verification.
- **Required tests:** actual-build inventory, anchor accuracy, duplicate/clutter, timeframe visibility, ownership, viewport invalidation and post-action verification.

### CT-ANALYTICS-001 — Verified native volume/auction tool availability

- **Semantic owner:** `feature/mt5-tools`.
- **Consumers:** `feature/validation`; displayed output is observed through existing CT-VIS-001/002 contracts.
- **Inputs:** actual installed MT5 build, verified native catalog and visible chart/indicator evidence.
- **Minimum information:** exact indicator/tool identity; native/custom status; source type; tick/real-volume semantics; formula/definition; parameters; session/anchor; build/locale; availability; screenshot/evidence and verification date.
- **Invariants:** no invented volume-at-price; no tick/real-volume conflation; no assumed native availability; no custom/EX5/external/API source without explicit scope approval; Intelligence does not import catalog internals.
- **Failure outcomes:** unavailable indicator, unknown formula, missing volume source, ambiguous session, build mismatch or unverifiable visual output.
- **State/lifecycle:** MT5 Tools owns catalog/availability semantics; Vision owns observations of the resulting visible chart; Validation independently reviews provenance.
- **Required tests:** real-build inventory, missing/renamed item, tick-versus-real-volume, unsupported parameters, session changes, stale output and no-fabrication negatives.

### CT-INT-001 — Authorized interaction request and approval decision

- **Policy/semantic owner:** `feature/mt5-interaction`.
- **Consumers:** MT5 Interaction workflow only. Windows Platform receives only the bounded primitive request exposed by its own CT-WIN-003 capability boundary; it does not consume this approval/policy contract.
- **Inputs:** an approved action intent/specification from MT5 Tools or a permitted navigation workflow, current CT-WIN-001 identity, fresh chart/visual context, and explicit human approval where required.
- **Minimum information:** action category, target identity, exact intended scope, preconditions, approval identity/state, approval time/expiry, evidence/context generation, and policy decision.
- **Invariants:** deny by default; approval is bound to the exact action, target, and relevant state; expired or mismatched approval is invalid; prohibited order/account-changing actions are unrepresentable or denied at every boundary; no implicit approval or fallback exists.
- **Failure outcomes:** denied, prohibited, missing approval, expired approval, target mismatch, stale context, unknown action, or policy evaluation failure.
- **State/lifecycle:** Interaction owns approval lifecycle and policy result; the Windows adapter receives only a narrow authorized primitive request, never policy authority.
- **Required tests:** absent/expired/replayed/mismatched approval, unknown action, alias of prohibited action, altered target, stale context, and policy-engine failure.

### CT-INT-002 — Narrow desktop action execution

- **Policy owner:** `feature/mt5-interaction`.
- **Platform adapter owner:** `feature/windows-platform` implements only the narrow desktop primitives exposed under CT-WIN-003; it does not consume CT-INT-002 or receive Interaction policy authority.
- **Consumer:** Interaction workflow only.
- **Minimum information:** one bounded, allowlisted UI primitive, verified target identity, action-specific coordinates/keys only where allowed, and a cancellation/deadline context. Exact primitive set must be approved in PH-01.
- **Invariants:** no unrestricted mouse/keyboard macro surface; no order/account-changing primitive; target identity and focus are revalidated immediately before action; coordinate-dependent actions require fresh CT-CHART-002; one action is executed at a time unless a separately approved atomic workflow exists.
- **Failure outcomes:** target lost, focus lost, input rejected, timeout, cancellation, desktop session change, or execution outcome unknown.
- **State/lifecycle:** Windows Platform owns OS input resources; Interaction owns sequencing, authorization, and stop behavior.
- **Required tests:** focus loss between authorization and execution, window replacement, cancellation, timeout, unsupported primitive, prohibited action mapping, and uncertain execution result.

### CT-INT-003 — Post-action visual verification

- **Semantic owner:** `feature/mt5-interaction`.
- **Consumers:** Interaction workflow and Validation. MT5 Tools receives only the managed-object reconciliation information it needs through its own CT-TOOLS-002 contract; it does not depend on this Interaction-owned verification contract.
- **Inputs:** action request/result, fresh CT-WIN-002 frame and CT-VIS-002 observation, expected postconditions.
- **Minimum information:** action identity, pre-action evidence reference, post-action evidence reference, observed postcondition, verification confidence, and terminal outcome (verified, failed, or unknown).
- **Invariants:** no success is reported without a valid postcondition; no stale frame can verify an action; unknown outcome stops dependent actions; failure/unknown evidence is retained according to the approved privacy/retention policy.
- **Failure outcomes:** postcondition absent, conflicting observation, capture failure, timeout, stale evidence, or verification uncertainty.
- **State/lifecycle:** Interaction owns verification semantics and workflow state; Vision owns observation semantics; Windows Platform owns capture mechanics.
- **Required tests:** no-op input, delayed UI, wrong chart, missing object, ambiguous object, stale frame, capture failure, and dependent-action stop after unknown result.

### CT-DATA-001 — Persistence and evidence repository boundary

- **Semantic owner:** each domain remains owner of its record meaning and invariants.
- **Infrastructure implementation owner:** `feature/data-storage`.
- **Consumers:** approved application/workflow owners through explicit repository ports; no domain module imports database implementation.
- **Minimum information:** typed domain records, stable identity, provenance, schema/version metadata, transaction scope, and explicit retention classification. Each semantic domain owner defines and owns its repository port; Data Storage owns only the concrete persistence adapter and infrastructure implementation.
- **Invariants:** storage does not redefine domain validity; transaction boundaries are explicit; partial failure is visible; integrity/provenance is verifiable; sensitive evidence follows approved access and retention rules.
- **Failure outcomes:** constraint violation, migration mismatch, transaction failure, corruption, unavailable storage, integrity mismatch, or recovery failure.
- **State/lifecycle:** Data Storage owns database schema, migrations, transactions, backup/restore and retention mechanisms; semantic record owners own meaning. Repository-port semantic ownership is resolved by ADR-PH01-001: the domain semantic owner owns the port; Data Storage owns the adapter.
- **Required tests:** migration, rollback, concurrent writes, partial failure, integrity, corruption, backup/restore, retention, and schema compatibility.

### CT-ENG-001 — Composition and lifecycle boundary

- **Mechanism owner:** `feature/engineering`.
- **Resource owner:** each adapter/component owns and releases its own resources. Engineering's composition root coordinates application startup and shutdown sequencing; MT5 Interaction owns stop/cancellation behavior for its sensitive UI workflows. Composition coordinates lifecycle but does not absorb domain state transitions or policy (ADR-PH01-002).
- **Consumers:** the composed runtime; domain/workflow consumers use only their explicitly owned contracts and lifecycle interfaces.
- **Minimum information:** explicit dependency construction, validated configuration, startup result, health/readiness state, cancellation propagation, and deterministic shutdown outcome.
- **Invariants:** no hidden service locator or global mutable dependency registry; configuration is validated before capability activation; a failed safety-critical dependency prevents the affected capability from starting; shutdown releases owned resources.
- **Failure outcomes:** invalid configuration, missing adapter, startup timeout, partial startup, cancellation, shutdown failure, or dependency health loss.
- **Required tests:** clean startup, invalid config, partial startup rollback, repeated start/stop, cancellation, resource leak, and dependency failure.

### CT-VAL-001 — Independent contract and acceptance evidence

- **Evidence owner:** `feature/validation`.
- **Consumers:** capability owners, release governance.
- **Minimum information:** requirement/CAP ID, contract ID, test identity, environment/build, inputs/fixtures, observed result, artifact reference, timestamp, and PASS/FAIL/BLOCKED/DEFERRED decision.
- **Invariants:** Validation does not own production feature behavior; tests must exercise public boundaries; mocks alone cannot prove target-runtime behavior; failed tests cannot be hidden, skipped, weakened, or relabeled as pass.
- **Failure outcomes:** missing environment, incomplete evidence, flaky/non-reproducible result, failed assertion, or unverified artifact.
- **Required tests:** evidence traceability, reproducibility, environment mismatch detection, and gate behavior for missing/failed evidence.

## 4. Cross-contract invariants

The following rules apply across all contracts:

1. **Evidence lineage:** every derived value that influences a proposal or action must retain a traceable path to its source frame and observation.
2. **Freshness:** freshness is checked at the point of use, not only when data is first produced.
3. **Coordinate-space safety:** every coordinate is tied to a named space and a specific chart/window/display generation.
4. **No authority escalation:** observation, analysis, tool proposal, approval, and execution are distinct states. A proposal is not approval; approval is not execution; execution is not verified success.
5. **Explicit uncertainty:** unknown, unavailable, invalid, stale, conflicting, and low-confidence are distinct outcomes where the distinction affects safety.
6. **Single mutable-state owner:** each mutable resource/state has one owner; consumers receive immutable snapshots or narrow operations.
7. **No silent recovery:** retries, fallback, or alternate target selection must be explicit, bounded, and safe. No retry may convert an unknown outcome into assumed success.
8. **No trading capability:** no contract in the current phase may represent or authorize order placement, modification, closure, or account-changing operations.
9. **Human control:** sensitive actions require a current, action-bound human confirmation.
10. **Auditability without secret leakage:** evidence and decisions are traceable while credentials, tokens, and sensitive content are not written to ordinary logs.

## 5. Proposed compile-time dependency graph

The arrows below mean **consumer depends on provider's public contract**. They do not mean the provider calls the consumer.

```text
feature/vision
  -> feature/windows-platform       (capture-frame contract implementation)

feature/chart-engine
  -> feature/vision                 (observation contracts)
  -> feature/windows-platform       (display-geometry contract only)

feature/intelligence
  -> feature/vision                 (validated visual-observation contract)
  -> feature/chart-engine           (chart-context and viewport contracts)

feature/mt5-tools
  -> feature/intelligence           (descriptive analysis contract)
  -> feature/chart-engine           (chart geometry and context contracts)

feature/mt5-interaction
  -> feature/mt5-tools               (tool proposal and managed-object contract)
  -> feature/chart-engine            (fresh geometry validation contract)
  -> feature/vision                  (post-action observation contract)
  -> feature/windows-platform        (narrow identity/input/capture ports)

feature/data-storage
  -> database/runtime dependencies only
  Implements approved persistence adapters; domain consumers must not import it.

feature/engineering
  -> selected application services and concrete adapters
  Composition root only; no domain decision ownership.

feature/validation
  -> public contracts and supported test seams
  Production workstreams must not depend on Validation.

feature/android-platform (future)
  -> approved application-facing client contract only
  No dependency on Windows runtime or local MT5 internals.
```

This graph is a candidate dependency allowlist. It is not permission to add every edge pre-emptively. Each edge must be justified by a named CAP/use case and tested by architecture rules.

## 6. Runtime information flow — distinct from dependency graph

The expected high-level permitted flow is:

1. Windows Platform verifies the target and captures a frame.
2. Vision validates/processes the frame and publishes immutable observations with provenance.
3. Chart Engine derives chart identity, region, viewport, and coordinate validity from observations and display context.
4. Intelligence produces descriptive chart-state results with explicit uncertainty.
5. MT5 Tools combines the analysis, chart context, and build-verified catalog to produce a drawing/indicator proposal.
6. Interaction revalidates target identity, freshness, geometry, allowlist, and human approval.
7. Windows Platform executes one narrow authorized primitive.
8. Interaction obtains a fresh frame, evaluates postconditions, and reports verified/failed/unknown.
9. Approved application workflows persist relevant records through the persistence boundary.
10. Validation independently verifies contracts and end-to-end behavior.

Not every use case traverses every step. Navigation-only workflows, observation-only workflows, and analysis-only workflows must not acquire unnecessary dependencies or permissions.

## 7. Explicitly forbidden edges and reach-through

| Consumer/source | Forbidden dependency or behavior |
|---|---|
| Vision | Intelligence decision internals, MT5 Tools, Interaction, database implementation |
| Chart Engine | OCR vendor internals, native mouse/keyboard implementation, database implementation |
| Intelligence | Windows APIs, input injection, database implementation, MT5 Tools private implementation |
| MT5 Tools | Direct OS input, direct database access, private Chart Engine/Vision internals |
| MT5 Interaction | Concrete Windows API imports, private domain imports, unrestricted input APIs |
| Windows Platform | Domain decision logic, tool selection, order/account operations |
| Data Storage | Domain decision modules and interaction workflow implementation |
| Engineering | Reinterpretation of domain policy or safety invariants; service-locator access |
| Validation | Production runtime imports or mutation of production state through hidden hooks |
| Android Platform (future) | Windows runtime, local MT5 process/window internals |
| Any workstream | Private-module imports, undocumented shared mutable state, hidden event channels, implicit retries, or direct database access outside its approved adapter boundary |

## 8. Boundary-specific acceptance gate

**Current maturity status — all 21 entries are candidate design contracts only.** They establish intended ownership, minimum semantic information, invariants, failure themes, and required test areas. They are not yet versioned public APIs or implementation-ready schemas. No entry is approved for implementation solely by appearing in this catalogue. Each must independently satisfy every item below, receive semantic-owner and Validation review, and be linked to approved CAP acceptance evidence.

A contract is not approved for implementation until its design record contains:

- Stable contract ID and linked CAP IDs.
- Named semantic owner and adapter implementation owner, where different.
- Named producers and consumers with a concrete use case for each edge.
- Input/output semantics, units, coordinate spaces, provenance, mutability, and freshness.
- Preconditions, postconditions, invariants, and invalid-input behavior.
- Typed failure categories, retryability, cancellation, timeout, and fail-closed behavior.
- Resource and state ownership, concurrency assumptions, and lifecycle.
- Security, privacy, authorization, and audit requirements.
- Compatibility/versioning strategy.
- Positive, negative, boundary, property/contract, adapter-conformance, and integration tests.
- Target-environment evidence required for acceptance.
- Independent review and recorded decision.

## 9. Unresolved decisions — deliberately not guessed

The following must be resolved during PH-01:

1. Exact contract schema and Python types, including immutable representation and serialization.
2. Exact clock contract types, timestamp precision/serialization, monotonic implementation, and cross-process clock-skew policy remain open; responsibility ownership is resolved by ADR-PH01-003.
3. Exact coordinate units, origins, rounding rules, transform error bounds, and supported DPI/display configurations.
4. Supported Windows/MT5 build matrix and the real native tool/indicator catalog.
5. Exact UI action allowlist and which actions are considered sensitive for human approval.
6. A distinct generic Application orchestration package is not approved. MT5 Interaction owns sensitive UI use-case workflows; Engineering owns composition-root mechanisms (ADR-PH01-002). Reconsider only with a concrete new CAP/use case.
7. Repository-port semantic ownership is resolved by ADR-PH01-001. Transaction boundaries, evidence byte storage, encryption, retention, backup, and recovery policy remain open and require data-governance/workload evidence.
8. Capture/OCR scheduling, concurrency model, queue limits, deadlines, cancellation, and shutdown order.
9. Contract compatibility policy and whether any external client contract is needed for the current PC release.
10. Exact public package tree and branch-to-package mapping.
11. Measurable quality thresholds for OCR, chart identity, classification, tool suitability, and post-action verification.
12. The supported behavior when MT5 dialogs, menus, themes, localization, or layouts differ from the validated build.

No unresolved decision may be silently converted into a default implementation assumption.

## 10. Next required design work

The next PH-01 artifact must convert this candidate catalogue into a reviewed contract registry and acceptance matrix. For each contract, record the exact schema only after the relevant environment and measurable acceptance criteria are known. Then derive machine-enforceable import rules from the approved dependency graph.

Do not create placeholder files or packages for these contracts. Do not start implementation from this proposal alone. No merge, branch-protection change, or change to `main` is authorized by this document.
