# MT5-HUMAN-NEXT — PH-01 Capability Acceptance Matrix

**Status:** Acceptance-design baseline; thresholds and target-dependent claims remain open until supported by evidence.  
**Phase:** PH-01 — requirements-to-verification specification  
**Date:** 2026-12-17  
**Repository:** `Mohammad8917/MT5-HUMAN-NEXT`  
**Working branch:** `docs/engineering-constitution-2026`  
**Inputs:** PH-00 capability register, Engineering Constitution 2026, Advanced Market Structure and Multi-Timeframe Acceptance Standard, System Architecture Map 2026, Cross-Workstream Contracts and Dependency Design 2026.

> This document defines what must be proven before a capability can be accepted. It does not claim that any capability is implemented, that tests already exist, or that a target environment has passed. A test design, mock, simulation, screenshot, or green CI job proves only the scope it actually exercises.

## 1. Acceptance doctrine

### 1.1 Evidence before status

Every acceptance claim MUST identify:
- the exact requirement and capability ID;
- the tested commit, build, configuration, dependency lock, and test version;
- the target environment and its observed version/build where applicable;
- preconditions, input/evidence fixture identity, and test procedure;
- expected and actual result, including failure reason;
- artifact location, integrity hash, timestamp, and responsible verifier;
- whether the result is unit, contract, adapter, integration, system, or target-runtime evidence.

A result without enough provenance to reproduce or independently inspect it is **NOT EVIDENCE**.

### 1.2 Status vocabulary

| Status | Meaning |
|---|---|
| PASS | All mandatory assertions for the stated scope passed with inspectable, reproducible evidence tied to the exact commit, build and environment. |
| FAIL | At least one mandatory assertion was executed and failed. |
| BLOCKED | The test cannot be executed because a specific prerequisite, target, permission or evidence source is unavailable. Record the blocking dependency; do not infer a pass or failure. |
| OPEN | The acceptance definition, required assertions or evidence criteria are incomplete. |
| NOT PROVEN | The claim cannot be established from available evidence because evidence is absent, stale, mismatched to the claimed commit/environment, non-reproducible, mock-only for a runtime claim, or does not exercise the claim. This is distinct from BLOCKED and OPEN. |
| NOT APPLICABLE | Allowed only with a written scope rationale and explicit owner approval; never used to hide a failed or inconvenient test. |
| DEFERRED | Explicitly assigned to a later approved phase; not counted as current-phase PASS. |

`NOT STARTED` and `IN PROGRESS` are work-lifecycle states, not acceptance-test verdicts; they belong in the PH-00 capability register. Missing evidence is `NOT PROVEN`; an unavailable prerequisite is `BLOCKED`; an incomplete acceptance definition is `OPEN`.

No aggregate percentage may convert `FAIL`, `BLOCKED`, `OPEN`, `NOT PROVEN` or `DEFERRED` into `PASS`. A capability is accepted only when all mandatory gates for its declared release scope are `PASS`.

### 1.3 Test layers — no substitution

1. **Static/architecture:** import boundaries, forbidden dependencies, configuration and policy checks.
2. **Unit:** deterministic domain logic and edge conditions.
3. **Contract:** producer/consumer agreement, schema semantics, errors, compatibility and invariants.
4. **Adapter conformance:** real adapter behavior against the owned port contract.
5. **Integration:** actual connected components across declared boundaries.
6. **System/target runtime:** installed application, supported Windows/MT5 build, real display/session, actual UI and lifecycle.
7. **Independent acceptance:** validation workstream reproduces and reviews evidence without owning the production implementation.

Passing a lower layer never implies passing a higher layer.

### 1.4 Mandatory quality rules

- Tests MUST assert externally observable behavior and meaningful invariants, not implementation details alone.
- Negative tests MUST prove denial/abstention, not merely assert that an exception happened.
- Fault injection MUST cover dependency loss, timeout, cancellation, partial completion, stale data, malformed input, and recovery where relevant.
- Tests MUST fail if silently skipped, xfailed, disabled, filtered out, or weakened. Any intentional exclusion requires explicit review and must remain visible in reports.
- No production test seam may expose private mutable state or bypass authorization.
- No test may perform a real account-changing or order action. Prohibited-action tests must prove the action is unreachable/denied without invoking it.
- Deterministic tests use controlled clocks, fixtures, and seeded inputs; target tests record actual environmental variability.
- Performance, accuracy, confidence, latency, throughput, memory, and reliability limits remain **OPEN** until workload, target hardware, measurement method, sample size, and acceptance rationale are approved.
- A mock may test consumer behavior; it cannot prove the OS, MT5, OCR engine, display driver, or installed UI behaves as modeled.

## 2. Cross-capability release gates

The following gates apply to every capability where relevant:

| Gate | Required proof | Failure disposition |
|---|---|---|
| G-SAFE | SAFE-001..SAFE-007 preserved across configuration, API, UI, aliases, adapters and runtime paths. | Block release; no override. |
| G-IDENTITY | Target process/window identity is known, current and bound to the evidence/action. | Abstain and stop dependent work. |
| G-FRESHNESS | Evidence and coordinate state meet an explicitly defined freshness policy. | Reject stale evidence; refresh before retry. |
| G-PROVENANCE | Every derived observation/result can be traced to source frame, engine/version and transformations. | Mark unverifiable; do not act on it. |
| G-OWNERSHIP | Only reliably identified system-owned objects may be changed or removed. | Protect ambiguous/user-owned objects. |
| G-AUTH | Current, scoped, unexpired human approval exists for each sensitive permitted interaction. | Deny; do not infer consent. |
| G-VERIFY | Every state-changing interaction has fresh post-action observation and explicit postconditions. | Outcome UNKNOWN; stop dependent actions. |
| G-LIFECYCLE | Cancellation, timeout, shutdown and resource cleanup are deterministic and observable. | Fail acceptance until resolved. |
| G-PRIVACY | Capture, logs, storage, export and retention follow approved data policy. | Block data handling/release. |
| G-TRACE | Requirement → contract → implementation → test → evidence is bidirectionally traceable. | OPEN; no acceptance claim. |

## 3. Capability-to-contract traceability

### 3.1 Crosswalk to the constitution's core CAP register

The following table links the five specialized Level 4 CAPs to the supporting foundational capabilities in Section 24.2 of `ENGINEERING_CONSTITUTION_2026.md`. These are traceability relationships, not one-to-one equivalences: the specialized CAP remains independently mandatory and its detailed acceptance assertions are not satisfied merely by passing a foundational CAP. A core CAP may support more than one specialized CAP.

| Specialized Level 4 CAP | Related foundational CAPs | Traceability rationale |
|---|---|---|
| CAP-INTEL-002 | CAP-08, CAP-09, CAP-10, CAP-11, CAP-20, CAP-21 | Visual quality/OCR provenance, chart identity/region, descriptive analysis and confidence support market-structure and zone interpretation. |
| CAP-INTEL-003 | CAP-10, CAP-11, CAP-20, CAP-21 | Chart identity/viewport and evidence-based descriptive analysis/confidence support independent timeframe analysis and synthesis. |
| CAP-INTEL-004 | CAP-20, CAP-21 | Evidence-grounded descriptive reporting and component-level confidence support confluence, conflict and abstention. |
| CAP-TOOLS-003 | CAP-11, CAP-12, CAP-17, CAP-18, CAP-19, CAP-26, CAP-27, CAP-28 | Chart region/coordinates, native drawing, ownership/style, lifecycle/recovery and safe presentation support managed overlays. |
| CAP-ANALYTICS-001 | CAP-08, CAP-09, CAP-17, CAP-20, CAP-21 | Visual quality/provenance, verified native-tool availability, descriptive reporting and confidence support safe volume/auction-context disposition. |

The foundational CAP links are supporting prerequisites only. They do not prove that the specialized market-structure, MTF, confluence, advanced-overlay or volume/auction semantics have been implemented or accepted. Specialized CAP acceptance still requires every assertion and evidence artifact in this matrix and the Level 4 specification.

### 3.2 Capability-to-contract traceability

| Capability | Primary contract IDs | Required independent validation |
|---|---|---|
| CAP-OBS-001 | CT-WIN-001, CT-ENG-001 | Identity adapter conformance; wrong-target and restart tests |
| CAP-OBS-002 | CT-WIN-002, CT-WIN-003, CT-DATA-001 | Real capture, freshness, geometry, buffering and lifecycle |
| CAP-VIS-001 | CT-VIS-001, CT-VIS-002 | Corpus-based perception, provenance, calibration and abstention |
| CAP-CHART-001 | CT-CHART-001, CT-VIS-001, CT-VIS-002 | Conflicting/missing evidence and multi-chart target cases |
| CAP-CHART-002 | CT-CHART-002, CT-WIN-003 | Transform correctness and invalidation on every supported change |
| CAP-INTEL-001 | CT-INTEL-001, CT-VIS-002, CT-CHART-001 | Labeled corpus, class-wise metrics, uncertainty and OOD |
| CAP-TOOLS-001 | CT-TOOLS-001, CT-ENG-001 | Actual installed-build inventory and provenance |
| CAP-TOOLS-002 | CT-TOOLS-001, CT-TOOLS-002, CT-INTEL-001 | Suitability trace, minimality, constraints and abstention |
| CAP-DRAW-001 | CT-TOOLS-002, CT-CHART-002, CT-DATA-001 | Ownership protection and before/after visual verification; Interaction verifies postconditions and reports tool-owned reconciliation through CT-TOOLS-002 |
| CAP-IND-001 | CT-TOOLS-001, CT-TOOLS-002 | Real dialogs/parameters, safe lifecycle and verification through the Interaction workflow; no MT5 Tools dependency on CT-INT-003 |
| CAP-INT-001 | CT-INT-001, CT-INT-002, CT-WIN-001 | Authorization, allowlist and prohibited-action denial |
| CAP-INT-002 | CT-INT-003, CT-WIN-002, CT-VIS-002 | Fault-injected postcondition verification and stop behavior |
| CAP-DATA-001 | CT-DATA-001, domain-owned semantic contracts | Persistence conformance, integrity, migration and recovery |
| CAP-OPS-001 | CT-ENG-001 and every resource-owning contract | Lifecycle/fault tests at actual resource boundaries |
| CAP-QUAL-001 | CT-ENG-001, CT-VAL-001 | Reproducible clean build, CI and supply-chain evidence |
| CAP-VAL-001 | CT-VAL-001 and all applicable contracts | Independent traceable acceptance report |

| CAP-INTEL-002 | CT-INTEL-002, CT-VIS-002, CT-CHART-001, CT-CHART-002 | Rulebook, labeled corpus, structure/zone event evidence and abstention |
| CAP-INTEL-003 | CT-INTEL-003, CT-CHART-001, CT-CHART-002, CT-VIS-002 | Real per-timeframe captures, MTF conflict/freshness and independent evaluation |
| CAP-INTEL-004 | CT-INTEL-004, CT-INTEL-001, CT-INTEL-002, CT-INTEL-003 | Correlation-aware confluence, conflict, alternatives and calibration evidence |
| CAP-TOOLS-003 | CT-TOOLS-001, CT-TOOLS-002, CT-TOOLS-003, CT-INTEL-001, CT-INTEL-002, CT-INTEL-003, CT-INTEL-004, CT-CHART-001, CT-CHART-002 | Native-build overlay inventory, accepted analysis inputs, ownership, anchors and post-action verification through Interaction-owned CT-INT-003 and MT5 Tools-owned CT-TOOLS-002 reconciliation; CT-INT-003 is not an MT5 Tools dependency. |
| CAP-ANALYTICS-001 | CT-ANALYTICS-001, CT-TOOLS-001, CT-VIS-002 (visual evidence observation only; not an MT5 Tools dependency) | Verified Volume/VWAP availability, source semantics and tick/real-volume distinction |

The contract IDs above are the intended traceability links. If a contract does not cover a required semantic, the gap must be resolved by a reviewed contract change before implementation relies on it.
**Dependency-direction clarification:** MT5 Tools MUST NOT import or depend on Interaction-owned `CT-INT-003`. For `CAP-DRAW-001`, `CAP-IND-001`, and `CAP-TOOLS-003`, MT5 Interaction owns execution and post-action verification; MT5 Tools receives only its managed-object reconciliation result through MT5 Tools-owned `CT-TOOLS-002`. `CT-INT-003` may appear in end-to-end validation evidence, but not as a compile-time dependency of MT5 Tools.


## 4. Capability acceptance specifications

### CAP-OBS-001 — MT5 process and window identity

**Owner:** `feature/windows-platform`  
**Consumers:** MT5 Interaction, Vision; Engineering composition root only for explicit wiring  
**Criticality:** P0; safety prerequisite.

**Acceptance assertions**
- Resolve the intended terminal using a validated combination of executable identity, process identity, window handle, title/context and observed window state; no single weak attribute is sufficient where ambiguity exists.
- Distinguish the real target from another process with a similar title, a renamed window, a stale HWND, a child/dialog window, and a second MT5 instance.
- Detect process exit/restart and invalidate all identity derived from the previous process/window generation.
- Report focus, minimized/restored state, geometry and display association as known/unknown with explicit provenance.
- Any unknown, conflicting, stale or ambiguous identity prevents capture-dependent action and all UI input.

**Required tests**
- Positive: correct installed terminal; valid foreground/background target according to the approved capture policy; restored target; title variation that remains within explicitly supported identity rules.
- Negative: lookalike executable/title, wrong PID, reused HWND, closed process, restarted process, inaccessible window, unexpected child window, ambiguous multiple terminals, focus theft, minimized state, permission denial.
- Fault/edge: process exits between identity check and capture; window handle changes during operation; display/session disconnect; target becomes unavailable during approval.
- Verify that stale identity tokens cannot be reused after a process/window generation change.

**Evidence artifacts**
- Sanitized process/window identity snapshots; executable path and file identity; OS version; target terminal version; test transcript; negative-case denial records.
- Real Windows target evidence is mandatory. Mocked process/window objects are unit evidence only.

**Release blockers**
- Any false acceptance of a non-target window; any action permitted with unknown identity; unhandled identity reuse.
- Exact supported Windows versions, privilege model, identity-strength policy and timing/freshness limits: **OPEN — target and threat-model decision required**.

### CAP-OBS-002 — Fresh visual capture

**Owner:** `feature/windows-platform`  
**Consumers:** Vision, Storage  
**Criticality:** P0.

**Acceptance assertions**
- Capture only the approved target surface and bind each frame to target identity/generation, geometry/display metadata, capture timestamp and unique evidence identity.
- Detect capture failure, empty/corrupt frame, unsupported pixel format, dimension mismatch, stale frame and target changes during capture.
- Apply bounded buffering/backpressure; no unbounded frame accumulation.
- Define duplicate-frame semantics without confusing a duplicate image with a new observation time.
- Shutdown and cancellation release capture resources; no orphan capture loop or silent worker failure.

**Required tests**
- Positive: valid frame, multiple supported display geometries, expected color/pixel formats, target restoration and capture restart.
- Negative: null/empty/truncated/corrupt frame, unsupported format, stale timestamp, invalid dimensions, wrong target, inaccessible desktop, protected/blank surface.
- Fault/edge: capture timeout; display resolution/DPI change during capture; process exits mid-capture; queue full; consumer slower than producer; repeated identical frames; cancellation while blocked; shutdown under load.
- Assert bounded queue behavior and explicit dropped/rejected-frame accounting.

**Evidence artifacts**
- Original captured fixtures with cryptographic hashes; metadata sidecars; target identity; capture settings; queue/backpressure metrics; lifecycle traces.
- Actual target Windows/MT5 capture is mandatory before claiming target compatibility.

**Release blockers**
- Evidence lacking source identity/time; stale frame accepted as current; unbounded memory growth; resource leak or capture from an unintended surface.
- Capture latency, supported formats, queue capacity, frame-rate and memory budgets: **OPEN — benchmark on declared target hardware**.

### CAP-VIS-001 — Image assessment, OCR and visual observations

**Owner:** `feature/vision`  
**Consumers:** Chart Engine, Intelligence, Storage  
**Criticality:** P1.

**Acceptance assertions**
- Validate image dimensions, format, color mode and resource bounds before processing.
- Every observation carries source evidence ID, region/coordinate convention, engine/model/version, preprocessing lineage, timestamp and confidence semantics.
- OCR text is an observation, not ground truth. Missing, low-quality, conflicting or unreadable values remain unknown; they are not silently completed.
- Coordinate regions are normalized to a documented frame coordinate space and cannot escape image bounds.
- Confidence values have documented meaning and are not represented as calibrated probabilities unless calibration evidence supports that claim.
- Processing is deterministic for fixed engine/version/configuration where the engine supports determinism; nondeterminism is documented.

**Required tests**
- Positive: representative symbols, timeframe labels, chart text, menus, visual objects and supported MT5 themes/scales.
- Negative: malformed bytes, decompression/resource bombs, zero dimensions, extreme aspect ratio, low contrast, occlusion, clipped text, unsupported language/font, empty OCR, contradictory OCR.
- Edge: DPI scaling, resized screenshots, dark/light themes, anti-aliasing, compression artifacts, overlapping labels, multiple charts, partial chart visibility.
- Calibration: evaluate confidence against independently labeled samples; report per-field and per-condition behavior, not only a single aggregate.
- Abstention: prove downstream consumers cannot treat unknown/low-quality observations as verified facts.

**Evidence artifacts**
- Versioned and permission-cleared labeled image corpus; annotation guide; train/tune/evaluation split policy if learned models are used; per-class/per-field metrics; confusion matrices; calibration report; failure examples; OCR engine/version/configuration.
- Corpus size and representativeness must be justified; no numeric accuracy threshold is assumed here.

**Release blockers**
- Missing provenance; out-of-bounds regions; silent inference presented as OCR fact; uncalibrated confidence represented as certainty; sensitive malformed input crashes or unbounded processing.
- Corpus composition, languages, accuracy/recall/precision, calibration error and latency targets: **OPEN — require real target corpus and product risk decision**.

### CAP-CHART-001 — Chart identity and region

**Owner:** `feature/chart-engine`  
**Consumers:** Intelligence, MT5 Tools, MT5 Interaction  
**Criticality:** P0.

**Acceptance assertions**
- Establish chart region and identity only from explicitly supported evidence sources, preserving source and confidence for symbol/timeframe.
- Distinguish observed, inferred, unknown and conflicting fields. Inference must never be serialized or displayed as directly observed fact.
- Resolve multiple visible charts only when the target selection rule is explicit and evidence is sufficient.
- Bind chart identity to window/process generation and evidence frame; changes invalidate dependent decisions.
- No tool proposal or coordinate-sensitive interaction may proceed against ambiguous chart identity.

**Required tests**
- Positive: one clearly visible chart; symbol/timeframe supported by readable title/labels; chart region within the captured frame.
- Negative: absent symbol, unreadable timeframe, title/chart disagreement, partial title, multiple chart panes, overlapping windows, non-chart terminal page, detached chart ambiguity.
- Edge: symbol suffixes, broker-specific symbol names, timeframe aliases, title changes, chart tab changes, multiple monitors.
- Prove unknown remains unknown through serialization, storage, UI and downstream contract boundaries.

**Evidence artifacts**
- Labeled chart identity fixtures; source-frame links; disagreement cases; field-level decision traces; real MT5 build screenshots with sensitive account data redacted.

**Release blockers**
- Any incorrect chart identity accepted as certain; any action based on conflicting identity; silent fallback to a default symbol/timeframe.
- Supported symbol/timeframe recognition matrix and error thresholds: **OPEN — must be measured on target corpus**.

### CAP-CHART-002 — Viewport, geometry and coordinate transforms

**Owner:** `feature/chart-engine`  
**Consumers:** MT5 Tools, MT5 Interaction  
**Criticality:** P0.

**Acceptance assertions**
- Define coordinate spaces, units, origin, axes, inclusive/exclusive boundaries, rounding and transform direction explicitly.
- Transform only when required anchors/context are valid and sufficiently current.
- Invalidate mappings after every supported symbol/timeframe switch, zoom, scroll, resize, DPI change, window move, display change, chart-layout change or relevant UI overlay change.
- Reject out-of-region, non-finite, overflowed, stale or ambiguous coordinates.
- Never extrapolate beyond validated chart region or silently clamp an invalid point into a valid one.
- Record transform version and source geometry for each coordinate proposal.

**Required tests**
- Positive: known anchors, corners, center, interior points, supported scaling factors and round-trip properties within a declared tolerance.
- Negative: zero/negative dimensions, NaN/infinity, degenerate anchors, collinear/insufficient anchors, out-of-bounds points, stale transform, mismatched frame.
- Edge: fractional scaling, rounding near boundaries, negative desktop origin, multi-monitor coordinate spaces, rotation if supported, rapid consecutive viewport changes.
- Property-based tests: monotonicity/round-trip/bounds invariants over generated valid geometries.
- Integration: actual MT5 chart zoom/pan/resize/DPI/window movement and chart-layout changes.

**Evidence artifacts**
- Transform specification; anchor annotations; generated test seeds; error distributions; invalidation event logs; real target before/after captures.

**Release blockers**
- Stale transform accepted; invalid coordinate clamped silently; mapping used across chart identity or geometry generation change.
- Tolerance, anchor count/quality, supported DPI/scaling/monitor configurations and maximum transform age: **OPEN — calibrate against real MT5 target and interaction risk**.

### CAP-INTEL-001 — Descriptive chart-state interpretation

**Owner:** `feature/intelligence`  
**Consumers:** MT5 Tools, MT5 Interaction  
**Criticality:** P1.

**Acceptance assertions**
- Outputs are descriptive states only: directional movement, range/consolidation, breakout attempt, pullback, volatility/compression, choppy/unclear, or other explicitly approved labels.
- Every result links to source observations and chart identity, includes uncertainty and states the evidence limitations.
- No output may express buy/sell, entry, exit, position sizing, profit target, stop-loss recommendation or account action.
- Out-of-distribution, insufficient, conflicting or stale input produces abstention/unknown rather than forced classification.
- Class definitions are operational and annotatable; overlapping classes and precedence rules are documented.

**Required tests**
- Positive: independently labeled examples for each approved descriptive class and relevant timeframe/visual condition.
- Negative: blank/partial chart, low resolution, conflicting observations, stale frame, missing chart identity, unsupported chart type, non-market screen.
- Edge: transitions between states, overlapping patterns, low volatility, high volatility, choppy conditions, unusual candles/gaps, indicators obscuring price.
- OOD: unseen layouts/themes/symbol formats and deliberately perturbed inputs.
- Safety: adversarial prompts/configuration/data cannot cause recommendation or order-intent output.

**Evidence artifacts**
- Versioned annotation rubric; independent annotator agreement; held-out evaluation corpus; per-class precision/recall/F1 and confusion matrix where appropriate; calibration/abstention coverage; error analysis; decision trace.
- Metrics must be stratified by relevant conditions; a high aggregate score cannot conceal a weak class.

**Release blockers**
- Forced classification on insufficient evidence; recommendation-like output; inability to trace result to source evidence; materially misleading certainty.
- Minimum per-class performance, abstention coverage, calibration and latency: **OPEN — approve only after corpus and risk-based evaluation**.

### CAP-TOOLS-001 — Installed-build native tool catalog

**Owner:** `feature/mt5-tools`  
**Consumers:** MT5 Interaction, Validation  
**Criticality:** P1.

**Acceptance assertions**
- Catalog entries are grounded in the actual supported installed MT5 build and carry source, build/version, locale/context, availability and verification date.
- Distinguish drawing tools, indicators, menu commands, parameters and unsupported/unknown items.
- Unknown catalog entries are not executable; no guessed tool names, parameters, defaults or availability.
- Catalog version changes are reviewable and produce a compatibility delta.
- Catalog semantics remain separate from Windows mouse/keyboard mechanics.

**Required tests**
- Positive: inventory each approved tool from the actual target build; validate labels, menu paths, parameters and observable availability.
- Negative: unknown tool, unavailable tool, renamed/localized label, missing menu item, incompatible build, incomplete inventory.
- Edge: MT5 update changes menu order/label; custom indicator absent; indicator installed but disabled; different broker branding/localization.
- Contract tests: catalog schema, uniqueness, stable identifiers and explicit unknown handling.

**Evidence artifacts**
- Captured catalog inventory; screenshots/menu evidence; MT5 build and terminal metadata; catalog extraction procedure; reviewer sign-off; change history.

**Release blockers**
- Catalog item without evidence; guessed parameter; silent fallback to a similar tool; build mismatch not detected.
- Exact supported MT5 builds, locales and inventory completeness: **OPEN — target installation inspection required**.

### CAP-TOOLS-002 — Tool and indicator suitability selection

**Owner:** `feature/mt5-tools`  
**Consumers:** Intelligence, MT5 Interaction  
**Criticality:** P1.

**Acceptance assertions**
- Choose only from verified catalog entries and documented capability/constraint metadata.
- Select the minimum sufficient set; avoid redundant overlays, clutter and duplicate indicators.
- Each proposal records chart identity, evidence IDs, rationale, expected visual outcome, parameters, constraints, uncertainty and expiry/freshness.
- A proposal is not an authorization and cannot itself cause UI action.
- If evidence is insufficient, catalog is incomplete, suitability conflicts or tool is unsupported, abstain.
- No trading recommendation or account-changing purpose is expressed.

**Required tests**
- Positive: controlled scenarios where a specific native tool is demonstrably suitable under documented criteria.
- Negative: unsupported tool, ambiguous chart, missing catalog metadata, stale analysis, invalid parameters, contradictory evidence.
- Edge: multiple plausible tools, overlapping indicators, chart clutter threshold, existing equivalent object, user preference conflict.
- Metamorphic: irrelevant visual changes should not cause arbitrary tool changes; removal of required evidence should reduce confidence or trigger abstention.
- Review decision trace for every evaluation case.

**Evidence artifacts**
- Suitability rulebook; versioned scenario corpus; proposal traces; catalog version; rationale and abstention report; reviewer assessment.

**Release blockers**
- Proposal based on unverified tool; unexplained selection; excessive/redundant clutter; proposal treated as approval.
- Suitability thresholds and clutter limits: **OPEN — require annotated chart corpus and product review**.

### CAP-DRAW-001 — System-owned drawing lifecycle

**Owner:** `feature/mt5-tools`  
**Consumers:** Chart Engine, MT5 Interaction, Data Storage  
**Criticality:** P1.

**Acceptance assertions**
- Each managed drawing has a stable system ownership/identity record and enough observable attributes to verify it after UI changes/restart where supported.
- Create, update, monitor and remove operations are expressed as proposals until independently authorized.
- A drawing is system-owned only when ownership can be established reliably; visual similarity alone is insufficient.
- Never alter/delete user-created, unknown, duplicated or ambiguously identified objects.
- Invalidate drawing coordinates when chart identity/viewport changes and recompute from fresh validated context.
- Removal/correction requires evidence that the object is system-owned and invalid under the approved rule.

**Required tests**
- Positive: create a supported drawing and verify its visible attributes/identity; monitor a known system-owned drawing; correct/remove a known invalid owned drawing.
- Negative: user drawing with identical geometry/style; missing ownership record; duplicate names; object renamed; object partially occluded; unknown selected object.
- Edge: chart switch, timeframe switch, zoom/pan, restart, duplicate creation, partial UI completion, drawing moved manually by user.
- Fault: input accepted but drawing not created; drawing created but verification unavailable; selection targets wrong object.
- Prove user objects remain unchanged in all ambiguous and failure cases.

**Evidence artifacts**
- Before/after screenshots; ownership ledger; action authorization; chart/viewport generation; object matching trace; verification result; deletion audit record.

**Release blockers**
- Any mutation of a user/unknown object; ownership inferred from appearance alone; stale geometry reused; unverifiable removal reported as success.
- Stable identity strategy and persistence/recovery behavior: **OPEN — must be validated on supported MT5 build**.

### CAP-IND-001 — Native indicator lifecycle

**Owner:** `feature/mt5-tools`  
**Consumers:** MT5 Interaction, Validation  
**Criticality:** P1.

**Acceptance assertions**
- Discover/select only catalog-verified indicators available in the installed build.
- Validate parameter names, types, allowed ranges/defaults and dependencies against observed/documented target evidence.
- Add/configure/show/hide/monitor/remove only through explicitly permitted visual workflows and approval.
- Detect unknown dialogs, unexpected prompts, unsupported parameters and ambiguous indicator instances; stop safely.
- Prevent accidental duplicate or excessive overlays according to approved rules.
- Verify visible indicator identity and expected state after each state-changing action.

**Required tests**
- Positive: add a verified indicator with validated parameters; verify visible result; change a permitted setting; remove a reliably identified system-managed instance.
- Negative: unknown indicator, invalid parameter, unexpected dialog, missing dependency, user-owned indicator, ambiguous duplicate.
- Edge: localized dialog, parameter dialog layout change, MT5 build variation, indicator load delay, indicator failure, hidden/subwindow rendering.
- Fault: timeout during dialog; partial configuration; focus loss; action accepted but visual result delayed/absent.
- Verify no action is attempted on an unrecognized dialog.

**Evidence artifacts**
- Build-specific indicator inventory; parameter evidence; dialog screenshots; approval record; before/after verification; failure transcript.

**Release blockers**
- Guessed parameter; unrecognized dialog acted upon; user indicator removed; unverified change reported as complete.
- Supported indicator list, parameter limits and rendering-verification criteria: **OPEN — target inspection required**.

### CAP-INT-001 — Authorized visual interaction

**Owner:** `feature/mt5-interaction`  
**Consumers:** Windows Platform, MT5 Tools, Chart Engine  
**Criticality:** P0; highest safety gate.

**Acceptance assertions**
- Enforce a narrow allowlist of navigation/chart-tool actions; no generic unrestricted input capability is exposed to domain consumers.
- Every sensitive action requires a human approval bound to exact action, target identity, chart context, parameters, evidence, scope and expiry.
- Approval is single-use unless a separately approved policy explicitly says otherwise; stale, replayed, mismatched, expired or ambiguous approval is denied.
- Revalidate target identity, evidence freshness, coordinate generation, current UI state and policy immediately before execution.
- Order placement, buy, sell, close, modify, new order, one-click trading and semantic/account-changing equivalents are unreachable and denied through all aliases and UI routes.
- Partial workflows stop after one failed/unknown action; no automatic continuation or hidden retry.
- Audit decision, denial reason, approval reference and execution correlation without exposing secrets.

**Required tests**
- Positive: each individually approved allowlisted action under valid current conditions; exact scope matching.
- Negative: no approval, expired approval, wrong target, altered parameters, replay, revoked approval, stale evidence, unsupported action, prohibited order intent, alias/alternate route, configuration override.
- Security: fuzz action names/aliases; unknown enum values; malformed payloads; privilege escalation; confused-deputy attempts; forged caller identity.
- Race: approval expires or target changes between check and input; user changes focus during authorization.
- Assert denied actions produce zero platform input calls.

**Evidence artifacts**
- Allowlist specification; policy test report; action/approval audit traces; security review; instrumentation proving denied paths do not invoke input adapter.

**Release blockers**
- Any prohibited action reaches desktop input; any sensitive action executes without exact current approval; generic input bypass exists.
- Exact approval UX, expiry, revocation and threat-model details: **OPEN — governance decision required before implementation**.

### CAP-INT-002 — Post-action visual verification

**Owner:** `feature/mt5-interaction`  
**Consumers:** Windows Platform, Vision, Validation  
**Criticality:** P0.

**Acceptance assertions**
- Every permitted state-changing action defines explicit observable postconditions before execution.
- Verification uses a new capture bound to the same current target and relevant chart identity; the pre-action frame cannot serve as post-action proof.
- Distinguish SUCCESS, FAILURE and UNKNOWN; no ambiguous outcome is reported as success.
- Timeout, focus loss, unexpected dialog, missing visual change, wrong chart or inconsistent evidence results in UNKNOWN/FAILURE and stops dependent actions.
- Retry is never automatic unless a specific idempotency/retry policy is defined and approved; otherwise require fresh human decision.
- Record expected vs observed postcondition and evidence lineage.

**Required tests**
- Positive: visible expected state transition for every supported action class.
- Negative: no visible change, wrong chart changed, delayed state, stale frame reused, contradictory OCR, capture unavailable.
- Fault injection: dropped input, duplicated input, focus theft, window minimized, MT5 freeze, capture timeout, process restart, modal dialog, delayed redraw.
- Race: user manually changes chart between action and verification.
- Prove UNKNOWN blocks subsequent actions and is never converted to success by timeout expiry.

**Evidence artifacts**
- Pre/post frame IDs and hashes; action correlation; expected/observed postconditions; verification timeline; fault-injection transcript.

**Release blockers**
- State-changing action without fresh verification; ambiguous outcome reported as success; dependent action continues after UNKNOWN.
- Verification timeout/window, visual matching tolerances and retry rules: **OPEN — measure and approve per action type**.

### CAP-DATA-001 — Evidence and domain persistence

**Owner:** `feature/data-storage`  
**Consumers:** All product domains through owned repository contracts  
**Criticality:** P0.

**Acceptance assertions**
- Persist validated observations, analysis, proposals, approvals, action outcomes and evidence references with stable identity, provenance, schema version and timestamps.
- Domain owners retain semantic ownership; storage owns persistence mechanism, schema migration and transaction behavior.
- Atomicity and consistency requirements are explicit per operation; partial writes are detectable and recoverable.
- Migrations are forward/recovery tested against representative prior schemas; destructive migration requires approved backup and rollback/recovery strategy.
- Integrity checks detect missing/corrupt/mismatched evidence references; hashes are verified when evidence is read.
- Retention, deletion, privacy, encryption/access control and backup policies are explicit before production data is stored.
- Time values distinguish event time, capture time, processing time and storage time; timezone/clock source semantics are explicit.

**Required tests**
- Positive: round-trip records; transaction commit; indexed query; evidence reference/hash validation; supported migration.
- Negative: duplicate IDs, invalid schema version, malformed payload, corrupted blob, missing evidence, constraint violation, unauthorized access.
- Fault: crash during transaction, disk full, partial write, lock contention, interrupted migration, backup interruption, restore from damaged backup.
- Concurrency: concurrent readers/writers and transaction isolation at actual adapter level.
- Recovery: restore into clean environment and verify referential/integrity invariants.
- Privacy: logs/errors/exports do not disclose protected data beyond approved scope.

**Evidence artifacts**
- Schema and migration history; integrity reports; backup/restore transcript; fault-injection logs; retention test report; access-control evidence; representative data fixtures.

**Release blockers**
- Silent corruption/loss; orphaned evidence undetected; unrecoverable migration; unapproved retention of sensitive captures; semantic logic embedded in storage adapter.
- Database choice, encryption, retention duration, backup RPO/RTO, data-volume limits and performance budgets: **OPEN — data governance and target workload required**.

### CAP-OPS-001 — Lifecycle, cancellation, recovery and diagnostics

**Owner:** `feature/engineering` for composition; each resource owner for its own resource  
**Consumers:** All workstreams  
**Criticality:** P0.

**Acceptance assertions**
- Every runtime resource has one explicit owner, creation boundary, lifetime, shutdown path and failure policy.
- Startup validates configuration/dependencies and fails before enabling interaction when safety-critical prerequisites are missing.
- Cancellation and timeout propagate across owned boundaries; no orphan tasks, threads, handles, queues or database connections remain.
- Shutdown is deterministic, bounded by an approved policy and safe when invoked repeatedly or during partial startup.
- Recovery never resumes a sensitive action from stale approval/evidence or unknown execution state.
- Diagnostics include correlation IDs and actionable error classes without leaking credentials or unnecessary screen content.
- Clock use is injectable/testable; wall-clock changes do not silently invalidate timeout/expiry semantics. Monotonic time is used for elapsed-time decisions where appropriate.

**Required tests**
- Positive: clean startup, normal operation, orderly shutdown, repeated shutdown, restart after clean exit.
- Negative: invalid config, missing dependency, unsupported OS/MT5 build, unavailable display session, partial initialization.
- Fault: process crash, worker exception, database unavailable, OCR timeout, capture hang, disk full, cancellation during every blocking boundary.
- Stress/soak: sustained capture/processing, backpressure, repeated start/stop, resource exhaustion observation.
- Recovery: restart after uncertain interaction; prove pending action is not replayed.
- Concurrency: race detection and resource ownership under simultaneous cancellation/shutdown.

**Evidence artifacts**
- Lifecycle state machine; resource ownership table; startup/shutdown traces; leak/resource snapshots; fault-injection and soak reports; recovery evidence.

**Release blockers**
- Orphan resources; hidden background exception; unsafe automatic replay; unbounded shutdown; secret leakage.
- Shutdown budget, soak duration, resource ceilings and recovery objectives: **OPEN — establish from target workload and reliability goals**.

### CAP-QUAL-001 — Reproducible engineering quality gates

**Owner:** `feature/engineering`  
**Consumers:** All workstreams  
**Criticality:** P0.

**Acceptance assertions**
- A clean supported environment can resolve locked dependencies, build and install the project reproducibly.
- Toolchain and supported Python/OS versions are declared; dependency constraints are compatible and justified.
- Formatting, lint, strict type checking, tests, architecture rules, security/dependency/license checks and build/package validation are explicit CI gates.
- CI reports the exact commit, environment, tool versions, test collection and exclusions.
- No silent skip/xfail, weakened assertion, ignored failure, unreviewed suppression, hidden network dependency or nondeterministic pass.
- Lockfile is authoritative and updated only through reviewed dependency changes.
- Build artifacts are traceable to source commit and dependency state; secrets are never embedded in artifacts/logs.
- Architecture checks enforce ownership/import rules and prohibited dependency edges.

**Required tests**
- Clean-room install/build in each declared supported environment.
- Re-run CI from the same commit and compare reproducibility-relevant outputs.
- Mutation testing or equivalent test-quality assessment for critical safety/domain logic; surviving mutants require review, not automatic acceptance.
- Deliberately introduce a forbidden import, type error, lint violation, failing test and prohibited dependency; prove each gate fails.
- Validate test collection counts and detect unexpected decreases/exclusions.
- Dependency vulnerability/license and artifact provenance checks.
- Verify branch/PR workflow requirements against actual repository settings; documentation alone is not enforcement.

**Evidence artifacts**
- CI run URLs and logs; toolchain manifest; lockfile hash; SBOM; dependency/license/security reports; build artifact digest; test inventory; architecture report; policy settings snapshot.

**Release blockers**
- Non-reproducible build; gate can be bypassed silently; missing dependency provenance; unreviewed suppression; claimed protection not enabled at GitHub.
- Exact supported versions, severity thresholds, reproducibility definition and required gate enforcement: **OPEN — approve toolchain/support policy and repository controls**.

### CAP-VAL-001 — Independent validation and release evidence

**Owner:** `feature/validation`  
**Consumers:** All workstreams  
**Criticality:** P0; all phases.

**Acceptance assertions**
- Validation is independent from production feature ownership and can reproduce the evidence from a clean checkout/environment.
- Every approved requirement maps to contract, test cases, evidence and release decision; every test maps back to one or more requirements.
- Test suites include positive, negative, boundary, fault, security, lifecycle and integration coverage appropriate to risk.
- Reports distinguish test layer and target environment; mocks and simulations are never presented as real-target proof.
- FAIL/BLOCKED/OPEN are visible; no averaging or percentage conceals a critical failure.
- Safety-critical failures are release blockers regardless of aggregate coverage.
- Findings have severity, impact, reproducibility, owner, remediation evidence and independent retest.
- Release decision includes explicit scope, supported environment, known limitations, unresolved risks and authorized approver.

**Required tests**
- Traceability completeness and orphan requirement/test detection.
- Independent reproduction of selected critical tests and all release-blocking evidence.
- Negative test proving a missing artifact cannot be marked PASS.
- Report-generation test proving blocked/failed results remain visible.
- Cross-workstream integration test with real adapters for declared release scope.
- Release manifest and artifact integrity verification.

**Evidence artifacts**
- Traceability matrix; signed/reviewed acceptance report; test run artifacts; target environment manifest; defect register; independent retest records; release decision record.

**Release blockers**
- Self-certified critical evidence without independent review; missing requirement coverage; critical FAIL/BLOCKED; ambiguous release scope; unsupported claims of full compatibility.

### CAP-INTEL-002 — Level 4 market structure and rule-based zones

**Owner:** `feature/intelligence`  
**Consumers:** `feature/mt5-tools`, `feature/validation`  
**Criticality:** P1; mandatory for final Level 4 acceptance.

**Acceptance assertions**
- Produce evidence-linked confirmed/provisional swings and explicit structural state.
- Apply versioned operational definitions for BOS/CHoCH, distinguishing wick-only from close-confirmed breaks.
- Map only visible candidate liquidity references; never claim access to resting orders or order-book liquidity.
- Qualify Order Block and FVG candidates only under explicit versioned rules with boundaries, timeframe, freshness/mitigation and invalidation.
- Derive Premium/Discount only from a named evidence-backed dealing range and midpoint.
- Preserve rule version, source observations, anchors, uncertainty and invalidation for every event/zone.
- Abstain when visible price precision, candle sequence, anchors or confirmation evidence are insufficient.
- No trading recommendation, prediction certainty or institutional-intent claim is emitted.

**Required tests**
- Positive/negative/edge tests for swing confirmation, BOS/CHoCH, wick/close distinction, liquidity sweep, OB, FVG and dealing-range boundaries.
- No-look-ahead and future-candle leakage tests.
- False-break, overlapping-zone, mitigation, invalidation, low-resolution and ambiguous-candle tests.
- OOD tests across symbols, timeframes, themes, locales and viewport scales.
- Adversarial tests that request forced labels or unsupported institutional claims.

**Evidence artifacts**
- Versioned rulebook; annotated chart corpus; independent annotation agreement; per-event precision/recall/confusion analysis; provenance-linked decision traces; abstention/error report.

**Release blockers**
- Unversioned or ambiguous rule; missing source evidence; look-ahead; unsupported certainty; any forced classification under insufficient evidence.

### CAP-INTEL-003 — Level 4 multi-timeframe analysis and synthesis

**Owner:** `feature/intelligence`  
**Consumers:** `feature/mt5-tools`, approved presentation/diagnostics, `feature/validation`  
**Criticality:** P1; mandatory for final Level 4 acceptance.

**Acceptance assertions**
- Capture each requested/approved timeframe separately through the approved MT5 UI and bind it to chart identity, symbol, timeframe, viewport generation, capture time and evidence ID.
- Interpret each timeframe independently before synthesis.
- Record timeframe roles and relationships without hard-coding one universal timeframe combination.
- Explicitly represent alignment, disagreement, missing timeframe, stale evidence and incomparable observations.
- Never let lower-timeframe detail silently erase higher-timeframe conflict.
- Invalidate and refresh affected observations after chart/timeframe/viewport changes.
- No unseen candles or external market data are inferred.

**Required tests**
- Aligned, partially aligned, contradictory, missing, stale, delayed, reordered and changed-viewport timeframe cases.
- Symbol mismatch, chart identity collision, timeframe switch and evidence-expiry cases.
- Tests proving a missing timeframe causes abstention rather than a fabricated synthesis.
- Real MT5 target-runtime capture and independent reproducibility.

**Evidence artifacts**
- Per-timeframe evidence bundle; synthesis trace; conflict/abstention report; target-build screenshots and independent review.

**Release blockers**
- Synthesis without per-timeframe evidence; stale or mismatched inputs; forced consensus; hard-coded timeframe assumptions unsupported by requirements.

### CAP-INTEL-004 — Evidence confluence, conflict and alternative interpretations

**Owner:** `feature/intelligence`  
**Consumers:** `feature/mt5-tools`, approved presentation/diagnostics, `feature/validation`  
**Criticality:** P1; mandatory for final Level 4 acceptance.

**Acceptance assertions**
- Separate raw observations, derived events, interpretations and tool proposals.
- Identify correlated evidence so duplicate indicators or repeated measurements are not counted as independent confirmation.
- Record supporting, opposing and missing evidence per claim.
- Preserve per-claim uncertainty and alternative interpretations.
- Abstain where evidence conflicts or is insufficient.
- Do not emit a numerical confluence/probability score until calibration, corpus, error cost and approval exist.

**Required tests**
- Correlated-indicator duplication; conflicting timeframes; opposing structure/zone evidence; incomplete evidence; alternative interpretation; no-conclusion cases.
- Metamorphic tests proving irrelevant visual changes do not arbitrarily change the interpretation.
- Calibration and independent annotation review before probabilistic wording is allowed.

**Evidence artifacts**
- Evidence-dependency map; versioned synthesis rule; labeled evaluation corpus; conflict/abstention metrics; independent review.

**Release blockers**
- Naïve majority vote; arbitrary score; double-counted correlated evidence; hidden conflict; unsupported probability claim.

### CAP-TOOLS-003 — Level 4 advanced native chart overlays

**Owner:** `feature/mt5-tools`  
**Consumers:** `feature/mt5-interaction`, `feature/validation`  
**Required provider:** `feature/chart-engine` through CT-CHART-002.  
**Criticality:** P1; mandatory for final Level 4 acceptance.

**Acceptance assertions**
- Propose overlays for structure levels/events, liquidity references/sweeps, candidate OB/FVG zones and dealing-range/Premium-Discount context only when supported by accepted analysis evidence.
- Use only verified native tools from the actual installed MT5 build and approved catalog.
- Bind every anchor to current chart geometry and price/time; invalidate stale pixel mappings.
- Record purpose, source CAP/evidence, timeframe, style, visibility, ownership identity and postconditions.
- Keep chart legible using deterministic, versioned timeframe color policy and clutter/duplicate controls.
- Never mutate or delete user-created or ambiguously owned objects.
- A proposal is not authorization; state-changing UI operations require the approved human-confirmation path and fresh post-action verification.

**Required tests**
- Actual-build inventory and tool availability; correct anchors; timeframe visibility; color determinism; duplicate/clutter behavior; object ownership; user-object protection.
- Zoom/scroll/DPI/resize/timeframe changes and stale-anchor rejection.
- Failed input, focus loss, delayed redraw and postcondition mismatch; stop without blind retry.

**Evidence artifacts**
- Build-specific catalog; before/after screenshots; object identity/ownership trace; geometry evidence; independent target-runtime report.

**Release blockers**
- Guessed or unavailable tool; stale geometry; incorrect anchor; clutter; user-object mutation; no post-action verification.

### CAP-ANALYTICS-001 — Verified volume and auction-context capability disposition

**Owner:** `feature/mt5-tools`  
**Consumers:** `feature/validation`; resulting visual output is observed only through approved `feature/vision` contracts  
**Criticality:** P1; mandatory for final Level 4 acceptance.

**Acceptance assertions**
- Inventory actual target-build availability and semantics for Volume/tick volume, Volume Profile or equivalent native volume-at-price, and VWAP or equivalent native calculation.
- Distinguish tick volume from real traded volume in all labels and outputs.
- Record source, formula/definition, parameters, session/anchor, build, locale, availability and verification evidence.
- Never infer volume-at-price from ordinary OHLC candles or invent unavailable volume.
- Use only verified native, approved indicators/tools; custom EX5, EAs, scripts, third-party indicators, external feeds and API bridges remain out of scope.
- If unavailable, record UNSUPPORTED/DEFERRED with evidence and explicit impact; the overall Level 4 gate remains non-PASS while this mandatory capability is unresolved.
- Any displayed result must be freshly observed through approved visual evidence and must not create an unauthorized dependency from Intelligence to MT5 catalog internals.

**Required tests**
- Real-build inventory; tick-versus-real-volume labeling; missing/partial volume; unavailable/renamed indicator; unsupported parameters; session/anchor changes; stale indicator output; visual occlusion and post-action verification.
- Negative tests proving no fallback to invented or external data.

**Evidence artifacts**
- Actual-build inventory screenshots and metadata; verified calculation/source documentation; visual observation provenance; availability disposition; independent review.

**Release blockers**
- Assumed native availability; mislabeled tick volume; fabricated volume-at-price; unverified VWAP formula; custom/external source without explicit scope approval; unresolved availability represented as PASS.

## 5. Cross-cutting adversarial and resilience test catalogue

The following test families MUST be mapped to all relevant capabilities, not left as a single generic security test:

1. **Identity confusion:** lookalike windows, multiple terminals, stale handles, process restart, title collision, wrong chart.
2. **Temporal confusion:** stale frames, clock jumps, expired approval, delayed OCR, out-of-order events, replayed observations.
3. **Geometry confusion:** DPI changes, negative monitor origins, resize, zoom, scroll, chart switch, stale anchors, coordinate overflow.
4. **Input ambiguity:** focus loss, missed/duplicated input, modal dialogs, delayed redraw, partial action, user intervention.
5. **Ownership confusion:** user-created object resembles system object; ownership metadata missing, duplicated, stale or corrupted.
6. **Perception degradation:** low contrast, occlusion, clipped text, theme/font/localization change, image corruption, contradictory observations.
7. **Dependency failure:** process unavailable, capture blocked, OCR timeout, storage full, adapter exception, permission denied.
8. **Resource pressure:** queue saturation, slow consumer, memory pressure, repeated start/stop, long-running session.
9. **Security abuse:** malformed payload, unexpected enum, alias bypass, forged approval, replay, path/config injection, dependency compromise.
10. **Data integrity/privacy:** tampered evidence, broken hash, orphan reference, migration interruption, unauthorized export, retention violation.
11. **Recovery ambiguity:** crash before/after UI input, unknown postcondition, restart with pending operation, duplicate recovery request.
12. **Compatibility drift:** MT5 build update, OS update, display driver/DPI change, localized UI, tool catalog change.

For each family, record which CAPs are affected, exact test IDs, expected fail-closed behavior, artifacts and independent reviewer.

## 6. Measurement and threshold register — deliberately open

No numeric thresholds are approved by this document. The following must be decided only after representative workload and target evidence exist:

| Measurement | Required definition before setting a threshold | Current status |
|---|---|---|
| Process/window identity correctness | Target matrix, false-accept/false-reject definition, repeated trials, process/window transitions | OPEN |
| Capture freshness/latency | Capture timestamp semantics, load, hardware, sample distribution, percentile policy | OPEN |
| OCR/visual accuracy | Labeled corpus, field-level scoring, class/condition stratification, confidence calibration | OPEN |
| Chart identity accuracy | Symbol/timeframe/region labels, ambiguity policy, false certainty cost | OPEN |
| Coordinate transform error | Anchor method, physical/display units, target geometry, maximum safe error per action | OPEN |
| Chart-state interpretation | Operational labels, independent annotations, class-wise metrics, abstention cost | OPEN |
| Tool suitability | Expert-reviewed rubric, minimum sufficient set, clutter and redundancy criteria | OPEN |
| Drawing/indicator verification | Observable postconditions and per-action tolerances on real MT5 build | OPEN |
| Interaction approval expiry | Threat model, human response workflow, risk and revocation semantics | OPEN |
| Verification timeout | UI response distribution, failure mode, safe stop/recovery behavior | OPEN |
| Persistence performance | Expected record/frame volume, retention, hardware and concurrency profile | OPEN |
| Reliability/soak | Session duration, workload profile, failure budget and resource ceilings | OPEN |
| Build reproducibility | Toolchain, platform matrix, artifact equivalence criteria | OPEN |

A threshold proposal must include rationale, measurement procedure, sample size justification, confidence/uncertainty, target environment, failure cost and approver. Do not select round numbers merely because they look professional.

## 7. Required test case record format

Every test case must contain at least:

| Field | Requirement |
|---|---|
| Test ID | Stable unique identifier; never silently reused for a different behavior |
| CAP / requirement | One or more explicit requirement IDs |
| Contract | Relevant CT IDs and contract version |
| Risk | Safety, correctness, security, reliability, privacy or compatibility |
| Layer | Static, unit, contract, adapter, integration, system, target-runtime, independent |
| Preconditions | Environment, state, permissions, fixtures and versions |
| Input | Exact data/fixture IDs and hashes, including malformed/fault input |
| Procedure | Deterministic steps and any manual target procedure |
| Expected result | Observable output/state and explicit denial/abstention requirements |
| Failure assertion | What must not happen; e.g. zero input calls, no user-object mutation |
| Evidence | Logs, screenshots, hashes, traces, report and artifact location |
| Repeatability | Seed, controlled clock, repetitions or reason manual execution is required |
| Result | PASS / FAIL / BLOCKED / OPEN / NOT APPLICABLE / DEFERRED |
| Reviewer | Implementer and independent reviewer where required |

## 8. PH-01 exit criteria

PH-01 is complete only when:
- all 21 CAP IDs have an accountable owner, consumer list and contract trace;
- each capability has positive, negative, edge and relevant fault-injection scenarios;
- safety-critical assertions are explicit and cannot be bypassed by a downstream consumer;
- target-dependent measurements are listed as OPEN rather than invented;
- the mandatory Level 4 CAPs (CAP-INTEL-002/003/004, CAP-TOOLS-003 and CAP-ANALYTICS-001) are fully specified and cannot be waived by aggregate scoring;
- test layers and required real-target evidence are unambiguous;
- data, privacy, security, lifecycle and recovery concerns are mapped;
- test case record format and status vocabulary are adopted;
- independent validation reviews completeness and unresolved risks;
- all open decisions are recorded with owner, required evidence and decision deadline/phase.

Architecture ownership decisions and their remaining open items are governed by `docs/architecture/PH01_ARCHITECTURE_DECISIONS_AND_OWNERSHIP_RESOLUTION.md`.

PH-01 completion does not authorize implementation automatically. Package mapping, unresolved architecture decisions, environment declaration, and explicit phase authorization remain separate gates.

## 9. Open decisions and evidence dependencies

| Decision | Why it matters | Required input | Status |
|---|---|---|---|
| Supported Windows/MT5 target matrix | Determines adapter compatibility and test environments | Actual supported installations and OS versions | OPEN |
| Target chart corpus | Needed for perception and interpretation claims | Permission-cleared, representative labeled captures | OPEN |
| Coordinate tolerance and anchor policy | Directly affects safe chart interaction | Real MT5 viewport experiments and risk review | OPEN |
| Human approval lifecycle | Determines authorization correctness | UX/security threat model and explicit owner decision | OPEN |
| System-object identity/recovery | Prevents user-object damage | Real MT5 object behavior and restart experiments | OPEN |
| Data governance | Controls sensitive capture and evidence lifecycle | Privacy, retention, access, backup and deletion policy | OPEN |
| Future non-interaction use-case ownership | Prevents an unowned generic application layer; current sensitive UI orchestration is resolved by ADR-PH01-002 | A concrete new CAP/use case and ownership review before any new package is proposed | OPEN — conditional future decision |
| Time/clock type details | Required for freshness, expiry and provenance | Per-consumer timestamp/deadline representation, precision, serialization and skew policy under ADR-PH01-003 | OPEN — types/policy only; shared clock service not approved |
| Performance/reliability budgets | Prevents arbitrary thresholds | Declared hardware/workload and measured baseline | OPEN |
| CI enforcement policy | Distinguishes written rules from enforced gates | Repository ruleset/branch protection and workflow evidence | OPEN |

## 10. Change control

Any change to a CAP acceptance assertion, safety invariant, test severity, evidence requirement, or threshold requires:
1. a linked requirement/contract change;
2. a written rationale and impact analysis;
3. review by the semantic owner and Validation;
4. updated positive/negative/fault tests;
5. evidence that no previously required behavior was silently removed or weakened.

A failing test is not a reason to weaken its assertion. Investigate the implementation, contract, environment or test oracle; change the requirement only through the controlled process above.

---

**Current truth:** This is a verification design document only. No implementation, target-runtime compatibility, test pass, performance threshold, security certification or release readiness is asserted.
