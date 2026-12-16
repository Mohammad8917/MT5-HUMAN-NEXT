# MT5-HUMAN-NEXT — Source-to-Target Architecture Audit

**Audit date:** 2026-12-16  
**Status:** Preliminary architecture audit; not a transfer authorization  
**Source repository:** `Mohammad8917/mt5-human`  
**Source commit audited:** `907ca71f9e5cb9f0e6e0c404340952b17351e2b5`  
**Target repository:** `Mohammad8917/MT5-HUMAN-NEXT`  
**Target branch:** `docs/engineering-constitution-2026`  
**Target constitution:** `docs/ENGINEERING_CONSTITUTION_2026.md`  
**Related target documents:**  
- `docs/architecture/ARCHITECTURE_DECISION_001_RESPONSIBILITY_DEPENDENCIES_CONTRACTS.md`
- `docs/architecture/SYSTEM_ARCHITECTURE_MAP_2026.md`
- `docs/architecture/DOMAIN_OWNERSHIP_DEPENDENCY_MATRIX_2026.md`

> This report records evidence visible at one immutable source commit. It is not a complete line-by-line code, test, security, runtime, or platform audit. It does not authorize code transfer, implementation, merge, or changes to `main`.

## 1. Audit scope and evidence quality

### 1.1 Snapshot identity

The source Git tree at commit `907ca71f9e5cb9f0e6e0c404340952b17351e2b5` returned a non-truncated recursive tree containing 67 blobs. The inventory includes:

- 42 Python files under `src/mt5_human`, including package initializer files.
- 17 Python files under `tests`, including `tests/__init__.py`.
- 8 non-Python blobs: CI workflow, gitignore, README, application YAML, screenshot placeholder, roadmap, pyproject and uv lockfile.

The complete tree inventory is the source of the counts. The audit inspected the principal runtime modules across charts, contracts, core, desktop, intelligence, interaction, manual-trading policy, storage, vision and interface, plus the entry point, project configuration, CI workflow, README and selected tests. It did not inspect every test or every source line. Therefore all findings below are explicitly scoped to inspected evidence.

### 1.2 Evidence rule

- **Confirmed:** directly visible in the cited source file at the audited commit.
- **Partial:** some behavior is visible, but end-to-end semantics or platform proof is missing.
- **Gap:** the inspected source does not implement the required capability.
- **Unverified:** requires additional source, runtime, CI, or target-environment evidence.

A capability is not considered complete merely because a class, method, test, or folder exists.

## 2. Executive findings

| Area | Source evidence | Assessment against target architecture |
|---|---|---|
| Windows process/window identity | `desktop/window_manager.py`, `desktop/terminal_launcher.py`, `desktop/window_focus.py` | Partial capability exists; adapter boundary not yet isolated behind target ports |
| Screenshot capture | `desktop/screen_capture.py`, `desktop/desktop_state.py` | Single-window capture path exists; continuous capture and stream controls are absent |
| OCR and image preprocessing | `vision/text_recognition.py`, `vision/image_preprocessor.py` | OCR path exists; token geometry/provenance and richer visual perception require audit/implementation |
| Chart identity | `charts/chart_reader.py` | Label extraction only; not a chart understanding engine |
| Coordinate mapping | `vision/coordinate_mapper.py` | Screen/image conversion only; not price/time-to-pixel chart geometry |
| Intelligence | `intelligence/reasoning/analysis_report.py`, `core/observation_pipeline.py` | Evidence-backed descriptive report exists; market-state interpretation is absent |
| MT5 tool catalog/drawings | Source tree contains no corresponding implementation module | Gap at audited snapshot |
| Interaction policy | `interaction/permissions/*`, `manual_trading/trading_policy.py` | Allow/deny policy exists; actual UI executor and human-approval workflow are not demonstrated |
| Storage | `storage/*` | SQLite repositories exist; transaction across complete pipeline, migration/recovery guarantees need further proof |
| Composition/dependency boundaries | `core/application.py`, `core/observation_pipeline.py`, interface modules | Concrete dependency reach-through exists; target architecture boundaries are not yet satisfied |
| Android client | No Android source in audited tree | Future-only; no implementation evidence |

## 3. Confirmed source-to-target mapping

| Source file(s) | Observed responsibility | Proposed target owner | Status |
|---|---|---|---|
| `desktop/window_manager.py`, `terminal_launcher.py`, `window_focus.py` | Process launch/identity, native window discovery and focus | Windows Platform | Partial; isolate behind ports |
| `desktop/screen_capture.py`, `desktop/desktop_state.py` | Capture one identified window and validate desktop geometry | Windows Platform | Partial; no continuous frame stream |
| `vision/image_preprocessor.py`, `vision/text_recognition.py` | Image preprocessing and Tesseract OCR | Vision | Partial; inspect token geometry and concurrency contract |
| `charts/chart_reader.py` | Parse symbol/timeframe labels from OCR text | Chart Engine / visual chart identity | Partial; not full chart engine |
| `vision/coordinate_mapper.py` | Convert screen coordinates and screenshot pixel coordinates | Chart Engine, consuming display geometry port | Misplaced coupling; imports concrete desktop types |
| `contracts/observations.py`, `contracts/evidence.py` | Observation/evidence data structures | Semantic owner to be resolved by contract registry | Partial; shallow immutability and timestamp defaults |
| `intelligence/reasoning/analysis_report.py` | Report structure and serialization | Intelligence | Partial; report model is not market intelligence |
| `interaction/permissions/allowed_actions.py`, `interaction_guard.py`, `manual_trading/trading_policy.py` | Action allowlist/denylist and manual-only policy | MT5 Interaction | Policy only; no action executor shown |
| `storage/database.py`, `*_repository.py` | SQLite connection and repositories | Data Storage | Partial; atomic workflow and lifecycle guarantees unproven |
| `core/observation_pipeline.py` | OCR/chart-label orchestration and persistence | Application use case / composition boundary | Responsibility overload and concrete dependencies |
| `core/application.py`, `main.py` | Application coordination and runtime startup | Application + Engineering composition root | Boundary needs decomposition |
| `interface/*.py` | Console reporting | Presentation adapter | Current console UI only |

The mapping is semantic and provisional. It does not prescribe a one-file-to-one-package transfer.

## 4. High-risk boundary violations and coupling

### 4.1 Observation pipeline owns too many layers

**Evidence:** `src/mt5_human/core/observation_pipeline.py` imports concrete `TextRecognition`, `ChartReader`, and three concrete SQLite repositories. Its `process()` method calculates evidence hash, saves evidence, runs OCR, parses chart labels, saves observations, constructs a report, and saves the report.

**Assessment:** Confirmed coupling between application orchestration, vendor OCR, chart parsing, and storage adapters. This violates the intended dependency-inversion boundary in the target design.

**Target correction:** Use-case orchestration should depend on explicit ports/contracts. The composition root should wire concrete OCR, chart, and persistence adapters. Transaction semantics must be designed separately; do not assume merely moving imports creates atomicity.

### 4.2 Application object is a composition and presentation hub

**Evidence:** `core/application.py` imports concrete desktop types, analysis report, interaction guard, UI panels, lifecycle/state/event bus, and observation pipeline. It constructs default collaborators internally.

**Assessment:** Confirmed broad coupling and mixed orchestration/composition/presentation responsibilities.

**Target correction:** Define use-case boundaries and constructor-injected ports. Move concrete construction to an explicit composition root. Keep UI presentation outside domain decisions.

### 4.3 Coordinate mapper depends on platform implementation types

**Evidence:** `vision/coordinate_mapper.py` imports `DesktopState` and `WindowInfo` directly from `desktop`. It converts screen/image pixels using window rectangle and image dimensions.

**Assessment:** Confirmed dependency direction conflict with the proposed target architecture. Its current behavior is not price/time chart transformation.

**Target correction:** Define a platform-neutral display-geometry contract and a separate chart viewport/price-time transform contract. Preserve distinct coordinate spaces and explicit calibration/freshness metadata. Never silently reinterpret existing screen/image conversion as chart geometry.

### 4.4 Presentation classes instantiate storage repositories

**Evidence:** `interface/analysis_panel.py`, `dashboard.py`, and `terminal_panel.py` import and instantiate concrete repositories.

**Assessment:** Confirmed presentation-to-storage coupling. This creates alternate construction paths outside a single composition root.

**Target correction:** Inject read-only query ports or presentation models; repository construction belongs in composition wiring.

## 5. Capability gaps established by inspected source

### 5.1 Chart understanding

**Evidence:** `charts/chart_reader.py` reads OCR `texts`, applies symbol/timeframe regular expressions, and returns the first selected symbol/timeframe. Its timeframe pattern is a fixed list.

**Confirmed scope:** OCR-derived text label extraction.

**Not demonstrated:** chart viewport segmentation, candle/bar recognition, price/time axes, swing points, trend/range classification, support/resistance, chart patterns, multi-timeframe reasoning, confidence calibration tied to chart regions, or native drawing placement.

Do not describe this component as a complete chart-analysis engine.

### 5.2 Coordinate geometry

**Evidence:** `CoordinateMapper` maps between physical screen coordinates and screenshot pixels using window bounds and image dimensions.

**Not demonstrated:** price-to-y or time-to-x mapping, chart plot-area detection, scale calibration, scroll/zoom invalidation, candle/time anchor mapping, or transform freshness checks.

### 5.3 MT5 drawing tools and indicators

The audited source tree has no dedicated MT5 tool inventory, drawing-object lifecycle, indicator lifecycle, ownership registry, or post-draw visual verification implementation.

**Assessment:** Gap at this snapshot. Native tool support must be discovered from the actual installed MT5 build; no inventory may be invented.

### 5.4 UI execution and human approval

**Evidence:** The interaction modules define an allowlist and deny order-related action names. `InteractionGuard.require_allowed()` raises for actions outside the allowlist. The inspected `main.py` workflow launches/focuses/captures MT5 but does not call a general mouse/keyboard executor.

**Assessment:** Policy is present; a general UI action executor and a durable human approval workflow are not demonstrated. The allowlist is not evidence that the allowed UI actions are actually executable.

**Safety interpretation:** Current absence of an executor is not a defect to bypass. Any future executor must be separately authorized, fail closed, and tested against the prohibited order-action set. Current safety settings remain unchanged.

## 6. Data integrity, contracts and storage concerns

### 6.1 Pipeline persistence is not one transaction

**Evidence:** In `ObservationPipeline.process()`, screenshot evidence is saved before OCR; OCR and chart observations are saved separately; the report is saved afterward through a separate repository call. The pipeline does not establish one transaction spanning all four stages.

**Assessment:** Partial persistence can occur if a later stage fails. Cross-repository atomicity is not demonstrated.

**Target correction:** Specify transaction/unit-of-work semantics, idempotency, recovery and orphan handling before changing persistence behavior.

### 6.2 Shallow immutability

**Evidence:** `Observation` is a frozen dataclass but exposes `data: dict[str, Any]`. Frozen dataclasses do not recursively freeze nested dictionaries/lists.

**Assessment:** The public contract is not deeply immutable.

**Target correction:** Define and test recursive immutability or an explicitly owned immutable representation. Do not silently change serialization compatibility.

### 6.3 Timestamp semantics

**Evidence:** `Observation`, `VisualEvidence`, and `AnalysisReport` default timestamps use `datetime.now` without timezone. The pipeline explicitly supplies UTC for evidence, but other construction paths can produce naive values.

**Assessment:** Mixed timestamp semantics are possible.

**Target correction:** Establish one documented aware-UTC contract, validation rules, serialization format, and presentation-time conversion policy. Preserve the constitution's time requirements.

### 6.4 Evidence persistence

**Evidence:** The pipeline computes SHA-256 from the image path and passes a path/hash/timestamp record to the screenshot repository.

**Assessment:** A digest and path metadata are present. This alone does not prove that image bytes are durably stored, path relocation is handled, backups include image bytes, or evidence can be recovered and verified.

**Target correction:** Define evidence byte ownership, content-addressing or immutable storage strategy, retention, backup/restore and integrity verification.

## 7. Safety boundary assessment

| Safety property | Evidence | Assessment |
|---|---|---|
| Automated order execution disabled | `TradingPolicy.automated_order_execution_enabled` returns false; Application rejects unsafe config values | Confirmed in inspected policy/config path; system-wide enforcement still requires architecture and integration tests |
| Human manual control required | `TradingPolicy.manual_control_required` returns true; config requires human confirmation | Policy flag confirmed; approval workflow not demonstrated |
| Order actions denied | Explicit order-action set; guard checks order action before allowlist | Confirmed for listed aliases; comprehensive alias/semantic bypass resistance requires threat analysis |
| Unknown action denied | Allowlist returns false for unknown names; guard raises | Confirmed for the inspected policy path |
| Actual mouse/keyboard execution constrained | No general executor found in inspected runtime path | Not demonstrated; do not infer safety from an executor that is absent |
| Chart coordinate safety | Only screen/image transform is present | Not sufficient for chart drawing or interaction |

The target must preserve `automated_order_execution = false` and `human_confirmation_required = true`. No trade/order action may be introduced by this audit.

## 8. CI and test evidence — limits

The source CI workflow at this commit runs a Python 3.13.17 matrix on Windows and Ubuntu, installs locked dependencies with uv, runs pytest with skip reasons, Ruff, and mypy. It also has UTC and America/Los_Angeles timezone jobs.

This establishes the configured workflow, not a fresh execution result. Historical CI evidence for this exact source commit must be cited separately when making a pass/fail claim. The selected test files demonstrate meaningful policy, pipeline, and OCR tests, but selected tests do not establish complete coverage of all target capabilities.

The following remain unverified by this source inspection:

- Full test-by-test traceability to requirements and safety invariants.
- Complete CI run identity, logs, skip reasons, and reproducibility at audit time.
- Coverage quality, mutation resistance, property-based tests and architecture-boundary enforcement.
- Installed MT5 build inventory and live Windows behavior.
- Cancellation, backpressure, resource leaks, multi-thread safety and shutdown races.
- Storage crash consistency, migrations, backup and restore.
- Security threat model and hostile/malformed OCR/UI inputs.

## 9. Reconciliation against target architecture matrix

| Target boundary | Source reality | Required decision before transfer |
|---|---|---|
| Windows Platform | Native Windows behavior embedded in desktop modules; other components import concrete types | Define narrow process/window/capture/display ports |
| Vision | OCR/preprocessing present; OCR component currently returns observation contract | Define visual result and token provenance contract |
| Chart Engine | ChartReader and CoordinateMapper are split across charts/vision, with different meanings | Separate chart identity, viewport geometry, and screen/display geometry |
| Intelligence | Report model and label-derived conclusion only | Define actual analytical requirements and abstention semantics |
| MT5 Tools | No implementation found | Discover installed-build catalog and define capability contract |
| MT5 Interaction | Policy/guard only | Define approval state, action plan, executor port, verification and prohibited-operation tests |
| Data Storage | Concrete repositories called from pipeline and presentation | Define repository ports, unit of work, evidence lifecycle and migrations |
| Engineering | Application constructs collaborators; no isolated composition root in inspected paths | Define explicit composition root and architecture CI |
| Validation | Tests exist but are not yet shown to enforce target dependency graph | Define contract/architecture/integration acceptance evidence |
| Android Platform | No source implementation | Keep future-only; define protocol only in its approved future phase |

## 10. Transfer classification

### Candidate for preservation after contract review

- Existing process/window identity checks and fail-closed ambiguity handling.
- Existing screen capture and desktop geometry validation.
- OCR preprocessing and extraction behavior, after contract/provenance/concurrency review.
- Existing manual-only trading policy and negative authorization tests.
- Existing SQLite repository behavior, after migration/transaction/evidence review.

Preservation means behavior must be characterized by tests before any refactor. It does not mean copy files unchanged into guessed target packages.

### Requires boundary redesign before transfer

- `core/observation_pipeline.py`
- `core/application.py`
- `vision/coordinate_mapper.py`
- UI panels that instantiate repositories
- Contract models with mutable nested data and mixed timestamp defaults

### Not transferable as a completed capability

- Full chart intelligence.
- Price/time chart coordinate transformation.
- MT5 native drawing/indicator automation.
- Continuous visual monitoring and frame deduplication.
- General UI action execution and human approval workflow.
- Android client.

These are gaps or partial foundations, not completed features.

## 11. Remaining audit work

This preliminary report must not be mistaken for PH-00 completion. Before source transfer:

1. Inspect every remaining production source file and all tests at the exact source SHA.
2. Trace each public method and data contract to tests and requirements.
3. Inspect full `pyproject.toml`, `uv.lock`, configuration, migration behavior, and CI logs.
4. Verify exact historical CI run IDs, commit SHA, job results and every skip reason.
5. Perform a dependency graph analysis over all production imports.
6. Review exception behavior, resource ownership, cancellation, timeouts, concurrency and shutdown.
7. Perform security and safety threat analysis, including action-name aliasing and trust boundaries.
8. Verify runtime behavior on the target Windows/MT5/Tesseract environment using captured evidence.
9. Reconcile all findings with the complete 40-section target constitution and approved architecture documents.
10. Produce a file-by-file transfer map with preserve/refactor/rewrite/defer/no-transfer decisions and explicit acceptance tests.

## 12. Current decision

**Decision: HOLD — no code transfer authorized.**

The source repository contains a useful visual-observation vertical slice and several reusable foundations. It does not yet satisfy the target architecture boundaries or the full MT5-HUMAN-NEXT product scope. The highest-risk issues are concrete dependency leakage, overloaded orchestration, screen/image coordinates being mistaken for chart geometry, incomplete interaction capability, and unproven end-to-end evidence transaction/recovery semantics.

The next safe step is to finish the complete PH-00 source audit and requirements traceability. Only after independent review and explicit user approval may a controlled, test-preserving transfer plan be executed. The target `main` branch remains untouched.
