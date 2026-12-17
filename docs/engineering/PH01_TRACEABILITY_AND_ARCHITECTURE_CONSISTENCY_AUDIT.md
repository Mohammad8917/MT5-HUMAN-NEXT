# MT5-HUMAN-NEXT — PH-01 Traceability and Architecture Consistency Audit

**Status:** HISTORICAL 16-CAP AUDIT SUPERSEDED — see Section 7 supplemental 21-CAP re-audit / IMPLEMENTATION NOT PROVEN  
**Date:** 2026-12-16  
**Branch:** `docs/engineering-constitution-2026`  
**Scope:** Cross-document identity/traceability checks and reconciliation of known architecture ownership decisions.  
**Not in scope:** Runtime import graph, executable contracts, source-code architecture, CI execution, target Windows/MT5 behavior, performance or security certification.
**Supersession notice (2026-12-17):** This is a historical 16-CAP audit. The current PH-00 register and PH-01 acceptance matrix on this branch each contain 21 CAP IDs, including CAP-INTEL-002, CAP-INTEL-003, CAP-INTEL-004, CAP-TOOLS-003, and CAP-ANALYTICS-001. The 16-CAP identifier-set PASS statements and conclusions below are therefore **not valid evidence for the current 21-CAP baseline**. This notice does not claim that a new 21-CAP audit has been completed; full CAP/CT/DEP traceability must be re-audited against one exact commit before integration or acceptance.  

## 1. Audit method

The review read the current versions of:
- `docs/requirements/PH00_BASELINE_AND_PRODUCT_CAPABILITY_REGISTER.md`
- `docs/requirements/CAPABILITY_ACCEPTANCE_MATRIX_PH01.md`
- `docs/architecture/CROSS_WORKSTREAM_CONTRACTS_AND_DEPENDENCY_DESIGN_2026.md`
- `docs/architecture/DEPENDENCY_EDGE_AUTHORIZATION_MATRIX_PH01.md`
- `docs/architecture/PH01_ARCHITECTURE_DECISIONS_AND_OWNERSHIP_RESOLUTION.md`
- `docs/architecture/DOMAIN_OWNERSHIP_DEPENDENCY_MATRIX_2026.md`
- `docs/architecture/SYSTEM_ARCHITECTURE_MAP_2026.md`
- `docs/ENGINEERING_CONSTITUTION_2026.md`

The audit compared stable identifier sets, inspected capability-to-contract traceability, checked decision references, and reviewed terminology where ownership decisions could be interpreted inconsistently.

A matching identifier proves only that a reference exists. It does not prove that the linked contract is semantically complete, correctly implemented, or independently tested.

## 2. Identifier consistency results

| Registry / document | Unique identifiers | Cross-document result |
|---|---:|---|
| PH-00 capability register | 16 CAP IDs | All 16 appear in the PH-01 acceptance matrix |
| PH-01 acceptance matrix | 16 CAP IDs | No extra CAP ID outside PH-00 |
| Cross-workstream contract register | 16 CT IDs | All 16 are referenced by the acceptance matrix |
| PH-01 dependency authorization matrix | 16 DEP IDs | All 16 dependency records are present |
| PH-01 architecture decision record | 12 ADR IDs | All 12 decision IDs are present in the decision register |

### 2.1 Capability-to-contract coverage

The acceptance matrix contains one traceability row for each of the 16 CAP identifiers. The set comparison found:
- Missing PH-00 capabilities in the acceptance matrix: **0**.
- Acceptance-matrix capabilities absent from PH-00: **0**.
- Registered CT identifiers absent from the acceptance matrix: **0**.
- CT identifiers referenced by acceptance but absent from the contract register: **0**.

This is an identifier-level coverage result, not a semantic sufficiency verdict. Each CT still requires detailed contract review, and every implementation must later pass contract conformance tests.

## 3. Architecture consistency issues found and corrected

### 3.1 Application role versus package/workstream ownership

**Finding:** The System Architecture Map used an Application logical layer and phrases such as “Application use cases orchestrate workflows”. Elsewhere, ADR-PH01-002 explicitly rejects a separate generic Application workstream, branch, or package at this stage. The Domain Ownership Matrix also used “Application” in consumer fields without defining whether this meant a package or a logical role.

**Risk:** A future implementer could create an unowned generic Application package or move sensitive UI orchestration away from MT5 Interaction.

**Correction recorded:**
- The System Architecture Map now labels application-facing coordination as a logical role only, not a standalone workstream/package.
- Sensitive MT5 UI workflows are explicitly assigned to MT5 Interaction.
- Engineering remains owner of composition-root construction and dependency wiring.
- The Domain Ownership Matrix defines the meaning of “Application” where retained in a consumer field and prohibits interpreting it as an approved package.
- The acceptance matrix uses explicit workstream names for consumers and no longer treats generic Application as a current owner.

**Governing decision:** ADR-PH01-002.

### 3.2 Clock responsibility versus a shared clock abstraction

**Finding:** The acceptance matrix's open-decision table described the unresolved issue as an “explicit shared time contract decision”, while ADR-PH01-003 says no shared clock contract or global clock service is approved.

**Risk:** The wording could be read as pre-authorizing a global clock abstraction contrary to the approved responsibility split.

**Correction recorded:**
- The acceptance matrix now describes the remaining question as per-consumer timestamp/deadline representation, precision, serialization and skew policy.
- It explicitly records that a shared clock service is not approved.
- The System Architecture Map and Cross-Workstream Contracts continue to assign clock-port ownership to each consumer and timestamp meaning to event producers; Engineering supplies adapters through composition.

**Governing decision:** ADR-PH01-003.

### 3.3 Acceptance consumer naming

**Finding:** Some acceptance specifications used shorthand such as “Interaction” and “Storage”, while the architecture documents use named workstreams.

**Risk:** Shorthand could create ambiguity in ownership, review routing, or future import policy.

**Correction recorded:** Acceptance consumer references were standardized to “MT5 Interaction” and “Data Storage” where those workstreams are intended.

### 3.4 Persistence-port and lifecycle ownership wording

**Finding:** CT-VIS-002 still described repository-port ownership as unresolved, although ADR-PH01-001 had already assigned each domain semantic owner its own repository port and Data Storage the concrete adapter. CT-ENG-001 also described the application workflow as owning orchestration and shutdown order, which was broader than ADR-PH01-002.

**Risk:** These phrases could cause domain repository semantics to migrate into Data Storage or cause composition-root lifecycle coordination to be confused with sensitive UI workflow ownership.

**Correction recorded:**
- CT-VIS-002 now assigns Vision the semantic observation/repository-port responsibility and Data Storage the concrete persistence adapter and infrastructure mechanism, consistent with ADR-PH01-001.
- CT-ENG-001 now assigns startup/shutdown sequencing to Engineering's composition root, component resource release to each resource owner, and sensitive UI workflow stop/cancellation to MT5 Interaction, consistent with ADR-PH01-002.
- The generic runtime consumer wording was narrowed to the composed runtime and explicitly owned contracts/lifecycle interfaces.

**Governing decisions:** ADR-PH01-001 and ADR-PH01-002.

### 3.5 Contract maturity and implementation-readiness boundary

**Finding:** The 16 contract catalogue entries consistently identify an owner, consumers, minimum semantic information, invariants, failure outcomes, and required test themes. However, the entries do not yet define complete versioned public schemas or implementation-level compatibility contracts. The registry itself already lists the detailed requirements that must exist before a contract is approved.

**Correction recorded:** The contract registry now states explicitly that all 16 entries are candidate design contracts only. Presence in the catalogue is not implementation approval. Each contract must independently complete the boundary-specific acceptance gate and receive semantic-owner and Validation review.

**Outstanding contract-definition gaps:**
- Exact typed inputs/outputs, immutable representation, serialization and schema/version compatibility.
- Complete typed error taxonomy, retryability, timeout, cancellation and partial/unknown outcome semantics for each boundary.
- Per-contract concurrency, resource ownership, lifecycle and shutdown guarantees.
- Security, privacy, authorization and audit requirements at the exact boundary.
- The exact current-release UI action allowlist and primitive mapping; no prohibited order/account-changing operation may be introduced.
- The actual supported MT5 build's verified native drawing/indicator catalogue and its provenance.
- Target-specific coordinate, OCR, identity, latency, reliability and resource thresholds supported by measured evidence.

These are design blockers, not permission to choose convenient defaults. They remain OPEN until evidence and explicit decisions close them.

### 3.6 Capture contract semantic ownership versus consumer requirements

**Finding:** CT-WIN-002 named Vision as semantic owner, while the PH-00 capability register, Domain Ownership Matrix, and dependency authorization matrix assign pixel capture request/result semantics to Windows Platform and make Vision its consumer.

**Risk:** The mismatch could reverse the intended compile-time dependency or create two competing owners for the capture-frame contract.

**Correction recorded:**
- Windows Platform now owns CT-WIN-002 capture request/result semantics and the capture adapter.
- Vision owns image-quality and perception-input requirements applied after receipt of a valid frame; those consumer requirements do not make Vision the owner of the desktop capture contract.
- The existing Vision → Windows Platform conditional dependency for CT-WIN-001/002 now matches the declared semantic ownership and consumer direction.

**Governing records:** PH-00 CAP-OBS-002, Domain Ownership Matrix, DEP-001, CT-WIN-002.

### 3.7 Native tool catalogue consumer direction

**Finding:** PH-00 and the acceptance matrix listed Intelligence as a consumer of CAP-TOOLS-001/CT-TOOLS-001, while the dependency authorization register defines the current direction as MT5 Tools consuming Intelligence analysis (DEP-006) and MT5 Interaction consuming the native catalog (DEP-008). The contract text also described Intelligence as a possible catalog consumer without an authorized current edge.

**Risk:** Intelligence could become coupled to MT5-specific UI/catalog details, reversing the intended responsibility: Intelligence describes chart state; MT5 Tools selects native tools using that result and its own catalog.

**Correction recorded:**
- CAP-TOOLS-001 consumers are now MT5 Interaction and Validation.
- CT-TOOLS-001 consumers are MT5 Tools selection logic, MT5 Interaction and Validation.
- Intelligence remains the provider of descriptive chart-state results through CT-INTEL-001 and is not a current consumer of the MT5-specific catalog.
- Any future catalog-summary consumer requires a concrete CAP/use case and a separately authorized dependency edge.

**Governing records:** DEP-006, DEP-008, CT-INTEL-001, CT-TOOLS-001.

### 3.8 Post-action verification dependency direction

**Finding:** MT5 Tools was listed as a direct consumer of the Interaction-owned CT-INT-003 verification contract, but no MT5 Tools → MT5 Interaction edge is authorized. The edge register also listed CT-INT-003 on the Interaction → Vision and Interaction → Windows Platform edges, even though CT-INT-003 is produced/owned by Interaction; the Windows edge omitted CT-WIN-002, which supplies the fresh capture frame.

**Risk:** A direct MT5 Tools dependency on CT-INT-003 could create a reverse edge and a cycle against the existing MT5 Interaction → MT5 Tools dependency. Incorrect contract IDs on provider edges could also obscure which provider actually supplies capture and verification capabilities.

**Correction recorded:**
- CT-INT-003 consumers are Interaction workflow and Validation. MT5 Tools does not import or depend on the Interaction-owned verification contract.
- MT5 Interaction reports managed-object reconciliation information through the MT5 Tools-owned CT-TOOLS-002 boundary, preserving the existing one-way dependency direction.
- CAP-INT-002 and the PH-00 consumer list no longer name MT5 Tools as a direct consumer of the verification contract.
- DEP-010 now references CT-VIS-002 only.
- DEP-011 now references CT-WIN-001, CT-WIN-002 and CT-WIN-003 for Windows identity, fresh capture and display/capability boundaries, plus the narrow CT-INT-001/002 execution request contracts.
- The Domain Ownership Matrix now distinguishes direct verification consumers from the tool-owned reconciliation information.

**Governing records:** DEP-008, DEP-010, DEP-011, CT-INT-003, CT-TOOLS-002.

### 3.9 Authorization policy versus Windows primitive contract

**Finding:** CT-INT-001 named the Windows capability adapter as a consumer of the Interaction-owned approval/policy contract, and DEP-011 listed CT-INT-001/002 as provider contracts on the MT5 Interaction → Windows Platform edge. Those entries conflicted with the invariant that Windows receives only a narrow authorized primitive and never receives policy authority. CT-WIN-003 already defines the Windows-owned narrow desktop capability boundary.

**Risk:** Passing Interaction policy types or approval state into the platform adapter would blur the security boundary and couple Windows implementation to domain policy.

**Correction recorded:**
- CT-INT-001 is consumed only inside the MT5 Interaction workflow. The Windows adapter does not consume approval/policy state.
- CT-INT-002 describes Interaction's bounded action-execution workflow semantics; the Windows adapter implements only the narrow primitives exposed by CT-WIN-003 and does not import CT-INT-002.
- CT-WIN-003 now explicitly excludes approval state and Interaction policy authority.
- DEP-011 now references only Windows-owned CT-WIN-001, CT-WIN-002 and CT-WIN-003 contracts.
- The ownership matrix explicitly prohibits giving the Windows adapter policy authority.

**Governing records:** CT-INT-001, CT-INT-002, CT-WIN-003, DEP-011, SAFE-001..007.

### 3.10 Product/platform edge provider-contract ownership check

After the ownership corrections above, the provider contract IDs on DEP-001 through DEP-011 were checked against the semantic owner named in each CT entry. The provider owner matches the contract owner for every contract on these eleven product/platform edges. This is a static document-level consistency check only; it does not prove that the future Python import graph or runtime adapter behavior conforms.

## 4. Baseline inventory snapshot correction

The PH-00 inventory record was refreshed to reference the inspected documentation-branch tree snapshot:
- Tree/commit snapshot: `6b7fc4761be4fbebc80392466136e94933e5d708`.
- Recursive tree result: 24 entries, 17 files, 7 directories, `truncated=false`.
- At that comparison snapshot, the documentation branch was 68 commits ahead / 0 behind `main`, and 50 ahead / 0 behind `development`.

These values are a historical snapshot attached to that exact commit, not a claim that the branch has not advanced since. Branch heads and comparison counts must be refreshed before any integration decision.

The inventory still shows no production `src/` tree, test suite, `pyproject.toml`, `uv.lock`, or Engineering/Validation CI workflow. PH-00 remains BLOCKED for reproducible implementation baseline and target-environment evidence.

## 5. Remaining unresolved items

The following are intentionally not declared complete:

1. Semantic review of every CT's complete input/output/error/lifecycle/compatibility contract.
2. CAP-to-owner and CAP-to-consumer review against all approved requirements, including future-scope exclusions.
3. Actual dependency graph and cycle analysis from production imports; no source tree exists to inspect.
4. Machine-enforceable architecture rules and forbidden-edge tests.
5. Exact public type definitions, serialization and compatibility/versioning policy.
6. Windows and MT5 supported target matrix and actual installed-build evidence.
7. Labeled visual corpus, OCR/perception evaluation, chart-state evaluation and uncertainty calibration.
8. Human approval threat model, expiry, revocation and race semantics.
9. Data classification, evidence redaction, retention, encryption, backup and recovery.
10. CI execution, exact check contexts, branch protection, independent reviewers and merge-blocking proof.
11. Performance, resource, reliability and soak-test budgets measured on declared target hardware.

Each item remains OPEN or BLOCKED under its governing register. This audit does not silently close any PH-00/PH-01 decision.

## 6. Audit conclusion

**Identifier-level traceability:** PASS for the compared CAP and CT sets.  
**Declared dependency/decision inventory:** PRESENT (16 DEP records; 12 ADR records).  
**Known terminology conflicts:** Corrected in the referenced architecture and acceptance documents.  
**Semantic completeness:** NOT PROVEN.  
**Executable architecture conformance:** NOT PROVEN.  
**Implementation/CI/runtime quality:** NOT PROVEN.  
**PH-00/PH-01 completion:** NOT GRANTED by this audit.

No source code, tests, CI jobs, branch protection, branches, PRs, or merge state were changed by this audit. The corrections recorded here are documentation-only and remain subject to normal review and integration governance.


## 7. Supplemental 21-CAP traceability and dependency-direction re-audit — 2026-12-17

**Exact reviewed commit:** `b4c9fee0a97a8bd99ca76ad6de8bb098a7bf9af0`  
**Scope:** PH-00 capability register, PH-01 acceptance matrix, cross-workstream contract catalogue, dependency-edge authorization matrix, domain ownership matrix, and Level 4 acceptance standard.  
**Evidence boundary:** Static document and identifier analysis only. No source implementation, runtime MT5 behavior, executable import graph, CI execution, or target-build inventory was tested.

### 7.1 Identifier-set results

- PH-00 capability register: **21 unique CAP IDs**.
- PH-01 acceptance matrix: **21 unique CAP IDs**, with **21 capability traceability rows**.
- PH-00 and PH-01 CAP identifier sets: **exact match**.
- Cross-workstream contract catalogue: **21 unique CT IDs**.
- Before this supplemental correction, the PH-01 traceability table explicitly exposed only 20 CT IDs because `CT-TOOLS-003` was abbreviated inside a slash-separated reference. The row is now expanded to full stable identifiers.
- Dependency authorization register: **16 DEP records**. The four Level 4 cross-workstream contracts `CT-INTEL-002`, `CT-INTEL-003`, `CT-INTEL-004`, and `CT-TOOLS-003` were not explicitly represented on the applicable provider edges. Existing edges DEP-004 through DEP-008 have been extended; no new workstream or dependency edge was created.
- `CT-ANALYTICS-001` is an MT5 Tools-owned capability contract, not a new cross-domain import. Its independent review is explicitly included in the Validation-only DEP-015 edge. Displayed output is observed through the existing Vision contracts; this does not authorize Intelligence or Vision to import MT5 catalog internals.

### 7.2 Dependency-direction defects found and corrected

1. **Interaction verification contract leaked into MT5 Tools traceability.** The CAP traceability rows for `CAP-DRAW-001`, `CAP-IND-001`, and `CAP-TOOLS-003` listed Interaction-owned `CT-INT-003` as a primary contract. This contradicted the contract catalogue and prior ownership decision: MT5 Tools must not depend on Interaction verification. Those direct references were removed. Interaction retains execution and post-action verification; MT5 Tools receives only its managed-object reconciliation result through MT5 Tools-owned `CT-TOOLS-002`. `CT-INT-003` may still be exercised by end-to-end Validation, not imported by MT5 Tools.
2. **MT5 catalog consumer direction was inconsistent.** The PH-00 and Domain Ownership matrices listed Intelligence as a consumer of MT5 Tools catalog/suitability outputs. The corrected direction is Intelligence → MT5 Tools as an analysis-input provider; MT5 Tools owns its catalog and consumes Intelligence's published analysis contracts. MT5 Interaction consumes typed proposals/catalog entries where required.
3. **Provider/consumer roles were reversed in several PH-00 rows.** Chart Engine was listed as a consumer of Intelligence MTF output and as a consumer of MT5 Tools overlays, despite supplying chart context/geometry. Windows Platform, MT5 Tools and Chart Engine were listed as consumers of Interaction execution/verification capabilities, despite being providers of narrow inputs. The PH-00 key-consumer descriptions are corrected to distinguish actual consumers, input providers, and test-only Validation.
4. **Contract catalogue maturity count was stale.** Its status line said 16 candidate contracts although the catalogue contains 21. The count is corrected; all remain candidate design contracts, not approved implementation APIs.

### 7.3 Level 4 dependency map

| Capability | Semantic owner | Required provider contracts | Consumer / execution boundary | Validation rule |
|---|---|---|---|---|
| `CAP-INTEL-002` | Intelligence | `CT-VIS-002`, `CT-CHART-001`, `CT-CHART-002` | MT5 Tools consumes accepted market-structure results | Rulebook, labeled corpus, no-look-ahead, provenance, abstention |
| `CAP-INTEL-003` | Intelligence | `CT-VIS-002`, `CT-CHART-001`, `CT-CHART-002` | MT5 Tools / approved presentation consumes MTF synthesis | Independent per-timeframe evidence, conflict, missing/stale handling |
| `CAP-INTEL-004` | Intelligence | `CT-INTEL-001`, `CT-INTEL-002`, `CT-INTEL-003` | MT5 Tools / approved presentation consumes confluence result | Correlation-aware evidence, alternatives, conflict and abstention |
| `CAP-TOOLS-003` | MT5 Tools | `CT-INTEL-001/002/003/004`, `CT-CHART-001/002`, `CT-TOOLS-001` | MT5 Interaction executes only approved proposals; reconciliation returns through `CT-TOOLS-002` | Actual-build catalog, anchors, ownership, clutter, freshness and postconditions |
| `CAP-ANALYTICS-001` | MT5 Tools | `CT-TOOLS-001` plus build-specific source/formula evidence | Validation reviews disposition; visible output is observed through Vision contracts | No assumed native availability, no tick/real conflation, no fabricated volume-at-price |

### 7.4 Remaining blockers — deliberately NOT PASS

- All 21 CT entries remain candidate design contracts. Exact typed schemas, error taxonomies, compatibility, concurrency, timeout/cancellation and lifecycle semantics are not yet fully approved.
- DEP rows are now aligned at the document level for the five Level 4 capabilities; this does not prove a future import graph conforms.
- Actual installed MT5 build availability and semantics for Volume Profile/VWAP remain unverified. No native availability claim is made.
- Level 4 rulebook, independently labeled corpus, annotation agreement, calibrated metrics and target-runtime evidence remain outstanding.
- The previous 16-CAP audit body is retained only as historical evidence and must not be used to claim current 21-CAP acceptance.
- No capability is declared implemented or PASS based on this document correction.

### 7.5 Supplemental verdict

**CAP identifier parity:** PASS (21/21).  
**CAP traceability row count:** PASS (21/21).  
**CT catalogue count:** PASS (21 candidate contracts).  
**Explicit Level 4 cross-workstream edge coverage:** corrected in DEP-004..DEP-008.  
**Interaction/MT5 Tools dependency direction:** corrected at the document level.  
**Semantic contract approval:** OPEN.  
**Executable architecture conformance:** NOT PROVEN.  
**MT5 target-build verification:** NOT PROVEN.  
**Level 4 product acceptance:** NOT GRANTED.  
**Implementation authorization:** NOT GRANTED.

