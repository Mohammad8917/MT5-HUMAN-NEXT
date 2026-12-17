# MT5-HUMAN-NEXT — Advanced Market Structure and Multi-Timeframe Acceptance Standard

**Status:** Normative PH-01 acceptance specification; implementation and target-runtime capability are NOT PROVEN.  
**Date:** 2026-12-17  
**Repository:** `Mohammad8917/MT5-HUMAN-NEXT`  
**Governing authority:** `docs/ENGINEERING_CONSTITUTION_2026.md`, Section 41  
**Related acceptance matrix:** `docs/requirements/CAPABILITY_ACCEPTANCE_MATRIX_PH01.md`  
**Related capability register:** `docs/requirements/PH00_BASELINE_AND_PRODUCT_CAPABILITY_REGISTER.md`

> This specification defines the minimum acceptable analytical depth for the intended product. It is not a claim that the features exist, are accurate, or have passed on a real MT5 installation. A name in this document is a requirement, not evidence of implementation.

## 1. Normative acceptance rule — Level 4 is the minimum

The final product's chart-analysis capability MUST meet the complete Level 4 acceptance profile in this document. Levels 1, 2, or 3 may exist as intermediate development checkpoints, but **MUST be rejected as final product acceptance**. No average score, number of indicators, number of drawings, attractive screenshot, or successful isolated demonstration may compensate for a missing mandatory Level 4 capability.

Level 4 is not defined as "draw every available object". It means evidence-grounded, multi-layered, multi-timeframe chart interpretation with explicit uncertainty, suitable tool selection, verified chart rendering, and safe abstention.

A Level 4 claim is permitted only when:
1. every mandatory Level 4 capability in Section 10 has an accountable owner and approved contract;
2. all mandatory CAPs in Section 10 are PASS with independent evidence;
3. all required target-dependent inventory and runtime checks are PASS on the declared Windows/MT5 build;
4. every conditional capability has a verified availability disposition; an unresolved or unavailable mandatory capability prevents an overall Level 4 PASS;
5. the full observation-to-analysis-to-proposal-to-human-authorization-to-visual-verification chain is demonstrated;
6. no safety, provenance, ownership, freshness, or prohibited-action invariant is weakened.

A capability may be marked DEFERRED only where this specification explicitly permits it. DEFERRED is never equivalent to PASS and cannot be hidden in an aggregate completion percentage.

## 2. Product and safety boundary

The system is a visual MT5 chart-observation and chart-tool management system. It is not a broker-data terminal, a signal service, an autonomous trader, or a substitute for human judgment.

Non-negotiable invariants:
- The analysis source is restricted to fresh, provenance-linked information visibly observed in the approved MT5 UI and approved visual processing of that evidence.
- No MT5 Python API, MQL5 bridge, broker API, external market-data feed, website, news feed, economic calendar, or hidden tick/depth/history source may be used in the current scope.
- The system MUST NOT claim access to candles, volume-at-price, order-book liquidity, or historical data that is not actually visible or otherwise explicitly authorized by a later scope change.
- `automated_order_execution=false` and `human_confirmation_required=true` remain mandatory. Analysis and drawing proposals do not authorize actions.
- Buy/sell, entry/exit, position sizing, profit-target, stop-loss, account-management, or guaranteed-prediction recommendations are prohibited.
- Only allowlisted visual chart interactions may be proposed. Order-related UI actions remain prohibited.
- User-created or ambiguously owned chart objects MUST NOT be modified or deleted.
- If evidence is insufficient, contradictory, stale, occluded, or outside the validated operating domain, the correct result is UNKNOWN/ABSTAIN — not a guess.

## 3. Mandatory Level 4 capability profile

### 3.1 Market structure and price-action interpretation — mandatory

The system MUST identify and distinguish, where supported by visible evidence:
- confirmed and provisional swing highs/lows;
- higher-high, higher-low, lower-high, and lower-low sequences;
- directional structure, range/consolidation, compression, expansion, and transition;
- structural break candidates and confirmed visual breaks;
- pullback/retracement versus a possible structural reversal;
- range boundaries and explicitly defined dealing ranges;
- equal/near-equal highs and lows only where the chart's price resolution supports a defensible tolerance.

A swing or break MUST carry its timeframe, source evidence, anchor coordinates in time/price terms, confirmation state, and invalidation/expiry conditions. A pivot that requires future candles for confirmation MUST NOT be labeled confirmed before those candles are visibly available. No look-ahead labeling is allowed.

### 3.2 BOS and CHoCH — mandatory, operationally defined

The implementation MUST define deterministic, versioned operational rules for:
- Break of Structure (BOS): a qualifying break in the direction of the currently established structure;
- Change of Character (CHoCH): a qualifying break against the currently established structure that may indicate a transition.

Each event MUST record:
- the prior structure state and the rule version used;
- the exact reference swing/level and timeframe;
- whether the break is wick-only or close-confirmed;
- the visible candle(s) supporting the event;
- event time, price/level, confirmation status, confidence and invalidation;
- whether the event is provisional, confirmed, invalidated, or ambiguous.

A wick crossing MUST NOT silently be treated as a close-confirmed break. Conflicting definitions found in trading literature MUST be resolved in the project's versioned rulebook and labeled-corpus protocol; the system MUST NOT switch definitions opportunistically to fit an example.

### 3.3 Liquidity mapping and sweep candidates — mandatory

The system MUST be able to map visible candidate liquidity references such as prior confirmed swing highs/lows, equal or clustered highs/lows where measurement tolerance is validated, and visible range extremes.

A Liquidity Sweep may be labeled only when a versioned rule establishes the required excursion beyond a reference and the required return/close behavior from visible candles. The output MUST say **candidate/visual liquidity reference**. It MUST NOT claim to see resting orders, stop orders, broker liquidity, institutional intent, or actual order-book depth.

### 3.4 Order Block candidates — mandatory

An Order Block is a rule-defined chart zone, not proof of institutional orders. The rulebook MUST specify:
- qualifying preceding candle or candle group;
- the displacement/structural event required to qualify it;
- bullish/bearish classification;
- proximal/distal boundaries and exact timeframe;
- freshness, mitigation/touch state and invalidation rule;
- overlap, duplicate and conflict handling;
- evidence and rule version.

A zone MUST remain a candidate unless the full rule and evidence pass. A visually convenient candle alone is insufficient. The system MUST NOT present an Order Block as a verified institutional position.

### 3.5 Fair Value Gap / imbalance candidates — mandatory

The system MUST define an explicit candle-sequence rule for bullish and bearish Fair Value Gap (FVG) or imbalance candidates, including required candle sequence and price-gap relationship, minimum resolvable gap relative to actual chart precision, upper/lower boundaries and timeframe, partial/full fill or mitigation state if observable, invalidation/overlap/duplicate rules, evidence references and rule version.

If candle boundaries or price precision cannot be resolved from the visible chart, the system MUST abstain rather than infer an FVG from pixels without a validated measurement model.

### 3.6 Premium / Discount and dealing range — mandatory

Premium/Discount MUST be computed only relative to an explicitly identified, evidence-backed dealing range and its midpoint. The range endpoints, timeframe, selection rule, freshness and invalidation MUST be recorded. Premium/Discount is a descriptive location label, not a buy/sell instruction or an independent prediction.

### 3.7 Multi-Timeframe Analysis (MTF) — mandatory

MTF MUST be a real cross-timeframe evidence process, not merely a timeframe label or a collection of unrelated screenshots.

For each analysis cycle, the system MUST:
1. define the requested/approved timeframe set and each timeframe's analytical role;
2. capture and validate each timeframe separately through the approved MT5 UI;
3. bind every observation to symbol, timeframe, chart identity, viewport generation, capture time, build and evidence ID;
4. derive structure and relevant zones independently per timeframe before synthesizing them;
5. record the relationship between higher-timeframe context, intermediate structure and lower-timeframe detail without forcing agreement;
6. identify alignment, conflict, missing timeframe, stale observation and invalidated mapping explicitly;
7. refresh evidence after any symbol/timeframe/zoom/scroll/layout change that invalidates chart context;
8. abstain from a combined conclusion if required timeframe evidence is missing, stale or incomparable.

The timeframe set MUST be configurable and evidence-driven; the system MUST NOT hard-code one universal combination such as H4/H1/M15 for every instrument or situation. Lower timeframe detail MUST NOT silently override a higher-timeframe conflict. No candle outside the captured viewport may be assumed.

### 3.8 Confluence, conflict and scenario quality — mandatory

The system MUST combine independent evidence without naïve majority voting or arbitrary additive scores. At minimum it MUST separate observations, derived events, interpretations and tool proposals; identify independent versus correlated evidence; report supporting, opposing and missing evidence; prevent multiple indicators measuring the same phenomenon from being counted as independent confirmation; preserve per-claim confidence and uncertainty; present alternatives where justified; and support a no-draw/no-conclusion outcome.

A numerical confluence score is prohibited until its definition, calibration, corpus, error cost and acceptance threshold have been independently approved. A score MUST NOT be presented as a probability unless calibrated and validated as such.

### 3.9 Volume and auction-context tools — mandatory capability disposition

The system MUST inspect the actual supported MT5 build and document the availability and evidence requirements for Volume/tick-volume display, Volume Profile or an equivalent verified native volume-at-price representation, and VWAP or an equivalent verified native calculation, including session/anchor definition and input source.

The system MUST distinguish tick volume from real traded volume. It MUST NOT infer volume-at-price from ordinary OHLC candles, invent missing volume data, or call a custom/unverified indicator native.

Volume Profile and VWAP may be used only when their actual source, calculation semantics, parameters, chart visibility and target-build availability are verified. If unavailable in the installed native catalog, they MUST be marked UNSUPPORTED or DEFERRED with explicit evidence and scope decision; the product MUST NOT claim full Level 4 acceptance while a required volume/auction capability remains unresolved. Custom EX5, scripts, EAs, third-party indicators, external feeds and API bridges remain prohibited unless separately threat-reviewed and explicitly authorized through scope change.

### 3.10 Advanced chart presentation and managed overlays — mandatory

Where visual presentation materially improves interpretation, the system MUST be able to propose and manage appropriate native chart objects for structure levels/swing references, BOS/CHoCH event levels and labels, liquidity reference/sweep zones, candidate Order Block and FVG zones, dealing-range midpoint and Premium/Discount boundaries, and timeframe-specific context.

Every proposal MUST include purpose, source CAP/evidence, timeframe, exact price/time anchors, style/color mapping, visibility policy, expected postcondition, confidence and expiry/invalidation. The MT5 Tools workstream owns native tool selection and object lifecycle; Chart Engine owns coordinate geometry; Interaction owns authorization and UI execution; Validation independently verifies the result.

The chart MUST remain readable. Minimum-sufficient presentation is required; all available objects MUST NOT be drawn at once. Timeframe color mapping MUST be deterministic, versioned and distinguishable from semantic bullish/bearish meaning. The system MUST detect duplicates and protect user-owned objects.

## 4. Evidence and semantic output requirements

Every Level 4 analysis cycle MUST be reproducible from a structured evidence bundle. At minimum, the bundle records:
- chart context: terminal/build identity, symbol, timeframe, chart/window identity, viewport generation, visible time/price range;
- visual evidence: capture ID/hash, capture time, source surface, dimensions, image-quality assessment, OCR/vision engine and version;
- observations: type, value/region, source frame, coordinate/price-time mapping, confidence, uncertainty and provenance;
- structure events: event type, timeframe, reference level/swing, confirmation state, rule version, source candles/evidence, invalidation;
- zones: zone type, boundaries, timeframe, creation evidence, freshness/mitigation/invalidation state and rule version;
- MTF synthesis: timeframe set/roles, per-timeframe results, alignment/conflict/missing evidence, freshness and synthesis rule version;
- confluence: supporting/opposing/independent evidence, correlated evidence groups, unresolved conflicts and abstention reason;
- tool proposals: verified catalog identity, purpose, anchors, style, timeframe visibility, ownership plan and postconditions;
- outcome: proposed/authorized/executed/verified/failed/unknown state, approval reference where required, before/after evidence.

All timestamps MUST be timezone-aware and provenance-linked. Derived values MUST retain source observation IDs and transformation/rule versions. A screenshot without machine-readable provenance is not enough for a Level 4 acceptance claim.

## 5. Tool-selection and drawing policy

Tool choice MUST be downstream of validated analysis, not a substitute for it. The sequence is: validate identity/freshness/viewport/image quality; establish visible structure and per-timeframe context; derive candidate events/zones using versioned rules; assess evidence; select minimum sufficient verified native tools; check existing objects/ownership/duplicates/clutter/visibility; produce a proposal, not authorization; obtain required human approval; execute one allowlisted action at a time; capture fresh evidence and verify every postcondition; stop on uncertainty or mismatch.

The system MUST NOT draw a structure label, zone or indicator merely because the feature is supported. It MUST also explain why no drawing is appropriate.

## 6. Confidence, abstention and failure behavior

Confidence MUST be separated across chart identity, image quality, anchor localization, event/zone classification, each timeframe result, MTF synthesis, tool suitability and post-draw verification. Confidence values MUST be calibrated against independently labeled data before being interpreted probabilistically. Until then, they are ordinal/heuristic only and MUST be labeled accordingly.

Mandatory abstention cases include unreadable price/time axis; insufficient visible candles; stale or mismatched timeframe evidence; unresolved symbol identity; unconfirmed swing; ambiguous break; unresolvable candle boundaries; conflicting MTF structure; unavailable volume source; unsupported indicator; unverified catalog item; uncertain object ownership; invalid geometry; or post-action mismatch.

A failed/unknown state MUST stop dependent drawing or analysis steps. No blind retry, forced classification, silent fallback or fabricated value is permitted.

## 7. Rulebook and data integrity

Every analytical definition MUST be versioned and testable. Rule changes require rationale and alternatives, impact analysis against the labeled corpus, updated positive/negative/boundary/regression cases, independent Validation review, comparison of false positives/negatives and abstention behavior, and explicit compatibility treatment for persisted analysis records.

The same evidence and rule version MUST produce deterministic outputs within the declared deterministic domain. Nondeterminism, model/version change or source-evidence difference MUST be recorded.

## 8. Required validation corpus and test matrix

The corpus MUST include multiple symbols, supported timeframes, MT5 themes/locales, chart zoom levels, display scales, trending/ranging/choppy conditions, transitions, gaps/unusual candles, low/high volatility, overlapping zones, missing/occluded indicators and deliberately ambiguous examples. Data licensing/privacy and retention requirements apply.

Required test families:
- swing confirmation without look-ahead; equal-high/low tolerance and precision limits;
- BOS versus CHoCH, wick-only versus close-confirmed break, false break and conflicting structure;
- liquidity reference mapping and sweep versus simple breakout;
- Order Block qualification, invalidation, mitigation, overlap and false candidates;
- FVG boundaries, partial/full fill, precision and non-gap near misses;
- dealing-range selection, midpoint and Premium/Discount boundary cases;
- MTF aligned, partially aligned, contradictory, missing, stale and changed-viewport cases;
- correlated evidence, duplicate indicators, contradictory evidence and no-conclusion cases;
- tick volume versus real volume labeling; missing volume, unavailable Volume Profile/VWAP, session/anchor changes and unsupported native indicator;
- drawing anchors, timeframe visibility, color determinism, clutter, duplicate detection, ownership protection and post-action verification;
- OOD layouts, localization, DPI, zoom, scroll, low resolution, occlusion and chart identity collision;
- prohibited recommendation/order output and adversarial prompts attempting to force a conclusion.

Every test must use the PH-01 test record format and link to one or more CAP IDs. Positive tests alone are insufficient; negative, edge, fault and OOD tests are mandatory.

## 9. Metrics and thresholds

No numeric accuracy, confidence, latency, false-positive, false-negative, clutter, or calibration threshold is invented here. Before Level 4 acceptance, the owner and Validation MUST approve annotation rubric and independent annotator procedure; representative sample size and stratification by symbol/timeframe/condition; per-event/per-zone precision, recall and confusion analysis; MTF consistency and contradiction metrics; abstention coverage and error cost; confidence calibration; target-runtime latency/reliability workload; and visual clutter/anchor/postcondition tolerances.

An unapproved threshold is OPEN. Any mandatory metric left OPEN prevents the affected CAP from PASS.

## 10. Mandatory Level 4 capability gates

| CAP | Required capability | Semantic owner | Minimum proof |
|---|---|---|---|
| CAP-INTEL-002 | Market structure, BOS/CHoCH, liquidity references/sweeps, Order Block and FVG candidates, dealing range and Premium/Discount | `feature/intelligence` | Versioned operational rulebook, labeled corpus, positive/negative/edge/OOD results, per-claim provenance and abstention |
| CAP-INTEL-003 | True multi-timeframe analysis and synthesis | `feature/intelligence` | Real MT5 captures per timeframe, independent per-timeframe analysis, conflict/missing/stale handling and independent evaluation |
| CAP-INTEL-004 | Evidence confluence, conflict analysis and alternative interpretations | `feature/intelligence` | Correlation-aware evidence model, conflict/abstention tests, calibrated or explicitly non-probabilistic confidence |
| CAP-TOOLS-003 | Verified native chart overlays for advanced structure and zones | `feature/mt5-tools` | Actual-build catalog, correct anchors/style/visibility, ownership protection, before/after screenshots and postconditions |
| CAP-ANALYTICS-001 | Volume/auction-context availability and safe use, including Volume Profile/VWAP disposition | `feature/mt5-tools` | Actual-build inventory, exact source/calculation semantics, tick-vs-real-volume distinction, target evidence and approved disposition |

These five CAPs are mandatory for the Level 4 profile. Their supporting links to the constitution's core CAP-01..CAP-32 register are defined in Section 3.1 of `CAPABILITY_ACCEPTANCE_MATRIX_PH01.md`; those links provide traceability and do not replace or reduce any specialized Level 4 assertion. If any mandatory CAP has an Acceptance Verdict other than PASS — including OPEN, NOT PROVEN, FAIL, BLOCKED, NOT APPLICABLE or DEFERRED — overall Level 4 acceptance is not PASS. NOT STARTED and IN PROGRESS are work-progress states, not acceptance verdicts. A formally approved product-scope change may revise this rule only through the controlled change process; it cannot be changed by implementation convenience.

## 11. Ownership and dependency boundaries

- `feature/intelligence`: semantic definitions, market-structure events, zones, MTF synthesis, evidence confluence, confidence and abstention.
- `feature/chart-engine`: chart identity, visible viewport, time/price geometry, coordinate transforms and invalidation.
- `feature/vision`: visual observations, OCR/vision provenance and source evidence; no market-strategy ownership.
- `feature/mt5-tools`: installed-build native tool/indicator catalog, tool suitability, advanced drawing specifications, object identity and lifecycle, and verified volume/auction tool availability.
- `feature/mt5-interaction`: allowlisted UI execution, authorization, human confirmation and post-action verification; no analytical interpretation.
- `feature/windows-platform`: generic Windows process/window/display/capture/input adapters only.
- `feature/data-storage`: persistence and integrity through approved repository contracts.
- `feature/validation`: independent acceptance, corpus governance, contract and target-runtime verification.

No new package, branch, generic framework or direct dependency is authorized by this document. Existing approved contract direction remains in force. Intelligence MUST NOT import MT5 UI mechanics or native tool catalog internals; MT5 Tools consumes descriptive Intelligence outputs through approved contracts. Visual results from newly displayed indicators flow back through approved visual evidence contracts, not an unauthorized reverse dependency.

## 12. Phase and release mapping

- PH-09 supplies chart identity, viewport and geometry prerequisites.
- PH-10 owns the Level 4 market-structure, MTF and confluence analytical core.
- PH-11 owns verified catalog and suitability for advanced native tools.
- PH-12 owns drawing geometry, managed object identity and lifecycle.
- PH-13 owns native indicator lifecycle and verified volume/auction tool availability.
- PH-15 proves the integrated observation-to-verification chain.
- PH-16 improves difficult conditions and coverage; it MUST NOT be used to postpone a mandatory Level 4 gate while claiming the final product is accepted.
- PH-17 release is blocked until every mandatory Level 4 CAP and all other release gates are PASS.
- PH-18 independently evaluates the completed product and residual limitations.

## 13. Explicit non-goals and prohibited interpretations

This specification does not authorize automated trading, order entry/modification or account operations; financial advice, trade recommendations, signal generation or guaranteed forecasts; broker/exchange order-book inspection or claims about actual resting liquidity; hidden market-data retrieval, external APIs, MQL5 bridge or MT5 Python API; unreviewed custom indicators, EX5 files, scripts, EAs or third-party plugins; deletion/modification of user-owned chart objects; or treating popular terminology as a universally objective market fact.

**Final rule:** Below Level 4 is NOT ACCEPTED as the final MT5-HUMAN-NEXT analytical capability. Level 4 itself is accepted only after every mandatory gate is independently proven; documentation alone is never PASS.
