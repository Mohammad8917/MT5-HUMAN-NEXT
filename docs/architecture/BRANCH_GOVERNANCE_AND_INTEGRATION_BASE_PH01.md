# Branch Governance and Integration Base — PH-01

**Status:** PROPOSED — NOT ENFORCED  
**Scope:** Git collaboration, branch lifecycle, pull-request flow, and controlled integration for the ten declared workstreams.  
**Working branch:** `docs/live-baseline-and-python-policy-20261216`  
**Decision authority:** Repository owner approval is required before this proposal is treated as an approved operating policy.

## 1. Purpose and non-goals

This document defines how work is isolated, reviewed, and integrated without confusing Git topology with software architecture.

It does not authorize implementation, branch creation/deletion/renaming, ref movement, rebasing, force-pushes, pull-request creation, or merging. It does not grant package/import boundaries. Those remain governed by the architecture decisions, contract registry, and dependency-edge authorization matrix.

A branch is a collaboration and change-isolation mechanism. It is not automatically a package, module, service, process, or runtime boundary.

## 2. Verified repository snapshot

The following table is the original audit snapshot captured earlier on 2026-12-16. It is retained as historical evidence and must not be interpreted as the current live-ref state:

| Ref | Observed HEAD | Relation |
|---|---|---|
| `main` | `50dc5c8967558825b053ae87227566aec0aeb16b` | Baseline |
| `development` | `b540987df9456c90ce67d9980f252d338f0a8126` | 18 commits ahead of main, 0 behind |
| `docs/engineering-constitution-2026` | `7f29fb336a461392d49bfa67ba8ff4499f54ab09` | 49 commits ahead of main; 31 ahead of development, 0 behind |
| All ten `feature/*` refs | `b540987df9456c90ce67d9980f252d338f0a8126` | Same starting commit as development |

**Snapshot validity:** The SHA and ahead/behind values in the table above are historical and superseded for current-state decisions. The refreshed pre-amendment snapshot is recorded in `docs/requirements/PH00_BASELINE_AND_PRODUCT_CAPABILITY_REGISTER.md`, section 1.1. The integration-base recommendation below remains PROPOSED and is not approved by this snapshot update.

The ten feature refs are:
- `feature/engineering`
- `feature/validation`
- `feature/windows-platform`
- `feature/vision`
- `feature/chart-engine`
- `feature/intelligence`
- `feature/mt5-tools`
- `feature/mt5-interaction`
- `feature/data-storage`
- `feature/android-platform`

At the observed shared feature/development commit, the recursive Git tree contained only nine tree entries and no implementation source/package tree. The observed `main` tree contained only `README.md`. These are snapshot facts, not claims about future repository state.

The repository returned an empty pull-request collection and an empty ruleset collection. The branch listing reported `protected: false` for the listed branches. A direct read of `main` branch protection was denied by the active GitHub integration; therefore no additional claim is made about hidden protection settings beyond the branch-list response. Current enforcement must be rechecked with an authorized repository-administration view before relying on it.

### 2.1 Current live-ref revalidation — 2026-12-16

The following values were independently re-read from GitHub immediately before the first amendment commit on `docs/live-baseline-and-python-policy-20261216`. Exact recursive tree responses were complete (`truncated=false`). See PH-00 section 1.1 for the full file inventory and tree SHAs.

| Ref | HEAD | Relation to `development` / `main` | Tree entries | Files / directories |
|---|---|---|---:|---:|
| `main` | `50dc5c8967558825b053ae87227566aec0aeb16b` | Baseline | 1 | 1 / 0 |
| `development` | `b540987df9456c90ce67d9980f252d338f0a8126` | 18 ahead of main; 0 behind | 9 | 5 / 4 |
| `docs/engineering-constitution-2026` | `777822044a1f38bba9f37b462ec83456eb33f48e` | 78 ahead of development; 96 ahead of main; 0 behind both | 26 | 19 / 7 |
| `docs/live-baseline-and-python-policy-20261216` (pre-amendment base) | `777822044a1f38bba9f37b462ec83456eb33f48e` | Same pre-amendment base as documentation branch | 26 | 19 / 7 |
| `docs/python-policy-reconciliation-20261216` | `e3515bf86a3bd6bf4c24194bf57033f34e631111` | 4 ahead of development; 22 ahead of main; 0 behind both | 9 | 5 / 4 |

Current branch listing returned 15 refs: `main`, `development`, the documentation branch, the Python reconciliation branch, this amendment branch, and ten `feature/*` refs. All ten feature refs still point to the exact `development` HEAD; they have no independent commits in the observed graph. The Python reconciliation branch is a separate documentation-only line based on `development`; it has not been merged or transferred into the documentation branch. The amendment branch was created from the documentation branch without moving or rewriting any existing ref.

At this snapshot, the pull-request collection returned 0, the Actions runs endpoint returned `total_count=0`, and the rulesets endpoint returned an empty list. Branch listing reported `protected=false` for all 15 refs. The active GitHub integration was denied direct read access to the `main` branch-protection endpoint (HTTP 403); full administrative protection configuration remains BLOCKED, not conclusively absent. No `CODEOWNERS` file appears in the complete documentation-branch tree. The constitution workflow is present on `development` and the documentation branch with identical blob SHA `d5b2263aa3819f7093c8924c214e7a211bb4a447`; it is a 40-section/PR-acknowledgement preflight only, not Engineering or Validation CI. No execution run was observed.

The integration-base recommendation below remains PROPOSED and is not approved by this live-ref refresh.

## 3. Integration-base decision — recommended, pending approval

### 3.1 Recommended topology

- `main`: protected release line; accepts only reviewed, qualified integration from `development`.
- `development`: sole shared integration base for current-release workstreams.
- `feature/*`: isolated workstream branches; pull requests target `development`.
- `docs/engineering-constitution-2026`: documentation authoring branch; documentation changes are proposed to `development` through a dedicated review, never used as a feature-branch base.
- Android remains future-only. Its branch may remain as a reserved workstream ref, but no current-release Android implementation is authorized.

### 3.2 Evidence and rationale

This is the least disruptive topology supported by the observed graph:
1. All ten feature refs already point to the exact current `development` HEAD.
2. `development` is a direct descendant of `main` with no reported divergence behind it.
3. The documentation branch is already a descendant of `development` and contains documentation evolution; it is not a clean integration base for implementation.
4. No feature branch currently contains an independent implementation history that needs to be preserved or reconciled.

Therefore, the recommended integration base is `development`, not the documentation branch and not `main`.

**Approval gate:** This recommendation becomes the operating rule only after explicit repository-owner approval. Until then, it is a proposal, not an enforced policy.

## 4. Branch lifecycle

1. A work item must have an approved capability/requirement ID, a named owning workstream, and an explicit scope before implementation starts.
2. New feature work starts from the latest verified `development` HEAD. Record the exact base SHA in the work item and PR description.
3. Existing feature refs at the common SHA are not recreated or moved merely to make them look independent. Their shared starting point is valid; independence is demonstrated only by subsequent scoped commits and review.
4. A workstream branch contains only changes owned by that workstream. Cross-workstream changes are split into separately reviewed PRs unless a documented, unavoidable atomic contract change is approved.
5. Long-lived feature branches incorporate newer `development` changes by an ordinary merge after review and CI planning. Do not rewrite shared branch history to synchronize it.
6. No force-push, force-with-lease, branch deletion, rename, reset, or ref movement is permitted under this policy.
7. A branch is not considered active implementation merely because it exists. Its status must be one of: RESERVED, READY, ACTIVE, BLOCKED, REVIEW, INTEGRATED, or RETIRED, with evidence and owner recorded.
8. Branch deletion after integration is not automatic. Retention/removal requires explicit owner approval and confirmation that no open work, audit evidence, or release traceability depends on it.

## 5. Workstream ownership and scope

| Branch | Accountable workstream | Allowed change scope | Hard exclusions / dependencies |
|---|---|---|---|
| `feature/engineering` | Engineering | Build, packaging foundations, CI, dependency policy, composition-root mechanisms, diagnostics infrastructure | Must not own domain semantics, domain repository ports, or safety authorization |
| `feature/validation` | Validation | Independent test harnesses, contract/architecture/safety/security/integration acceptance evidence | Must not own production feature behavior or weaken tests to obtain green status |
| `feature/windows-platform` | Windows Platform | Process/window identity, capture, display geometry, narrow desktop primitives | No chart interpretation, OCR meaning, tool selection, authorization, or order actions |
| `feature/vision` | Vision | OCR integration, image processing, visual observations, confidence and provenance | No chart-domain ownership, UI action authorization, or persistence policy |
| `feature/chart-engine` | Chart Engine | Chart identity, viewport/geometry, coordinate transforms, chart structure | No OS capture mechanism, market recommendations, or action execution |
| `feature/intelligence` | Intelligence | Descriptive chart-state interpretation and uncertainty/abstention | No order recommendation/execution, direct desktop control, or tool permission |
| `feature/mt5-tools` | MT5 Tools | Verified native MT5 tool/indicator catalog and drawing/indicator proposals | No authorization decision or direct UI execution; catalog must be grounded in target MT5 build |
| `feature/mt5-interaction` | MT5 Interaction | Human approval, authorization, allowed UI workflow orchestration, execution coordination, post-action verification | No order actions in current release; must enforce system safety invariants |
| `feature/data-storage` | Data Storage | Concrete persistence adapters, migrations, transaction and storage mechanics | Domain meaning and repository-port ownership remain with each semantic domain owner |
| `feature/android-platform` | Android Platform | Future Android client only, after explicit future-phase authorization | No current-release implementation; no dependency on Windows internals |

These assignments express workstream accountability, not finalized package paths. Contract ownership and dependency authorization remain authoritative.

## 6. Pull-request protocol

Every change enters its target branch through a pull request. Direct pushes to `main` and `development` are prohibited once repository enforcement is configured.

Each PR must:
- identify its exact base and head SHA;
- link approved CAP/requirement IDs and relevant contract IDs;
- state the single workstream owner and bounded scope;
- list changed public contracts and dependency edges;
- include positive, negative, boundary, failure-injection, and regression evidence appropriate to risk;
- demonstrate that no safety invariant or prohibited capability was weakened;
- include migration/compatibility/lifecycle implications where relevant;
- report all required checks without skipped, xfailed, disabled, or silently excluded tests;
- remain Draft until its author declares scope complete and evidence available;
- receive review from someone other than the author; self-approval is not independent review;
- remain unmerged until all required checks and approvals pass and the repository owner explicitly authorizes merge.

If an independent reviewer is unavailable, the PR remains BLOCKED; the requirement is not replaced by self-approval.

### Merge strategy

After repository-owner approval, use a merge commit for the controlled `development` → `main` release integration so the release boundary and included integration history remain explicit. For workstream PRs into `development`, prefer squash merge only when the PR is one cohesive, independently reviewed change and the PR record preserves the source/head SHA and evidence. Use a merge commit instead when multiple commits represent necessary reviewable milestones or when preserving branch topology is required. Do not rebase or force-update shared refs.

No merge method is enabled or executed by this document.

## 7. Integration order and parallel work

Integration order follows approved dependency contracts, not branch names or package assumptions.

1. Engineering quality/build foundation and Validation independent harness may proceed in parallel.
2. Windows Platform establishes the narrow desktop capability contracts.
3. Vision integrates against the approved capture/evidence contracts.
4. Chart Engine integrates against approved visual-observation and geometry contracts.
5. Intelligence integrates against descriptive chart-state contracts.
6. MT5 Tools integrates against chart context and verified native-tool catalog contracts.
7. MT5 Interaction integrates only after tool proposals, authorization contracts, human approval semantics, and post-action verification are accepted.
8. Data Storage adapters integrate after each domain-owned repository port is stable; storage implementation may be investigated earlier but must not define domain semantics.
9. Engineering completes outer composition and lifecycle wiring after the required provider contracts stabilize.
10. Validation independently qualifies integrated behavior and release evidence.
11. Android remains outside the current-release integration sequence.

A PR may be split into smaller contract-first increments. A provider contract must be accepted before a consumer depends on it. No bulk merge of all ten branches is permitted.

## 8. Required repository enforcement — desired state, not current state

The following controls are required before the repository treats this policy as enforced:

- Rulesets or branch protection for `main` and `development`.
- Require pull requests; prohibit direct pushes and force pushes.
- Prevent branch deletion for protected integration refs.
- Require at least one approval from someone other than the PR author.
- Dismiss stale approvals when new commits change the reviewed diff; require approval of the latest head.
- Require all conversations resolved.
- Require exact-head required status checks; do not accept checks from an older head SHA.
- Require branch to be up to date with its base before merge, or use an equally strict queue that revalidates the exact merge candidate.
- Restrict who may bypass rules; default to no bypass.
- Apply least-privilege GitHub Actions permissions and pinned third-party actions.
- Add CODEOWNERS only after real accountable reviewers/teams are confirmed; do not invent teams or assign fictitious owners.
- Protect workflow and governance files with appropriate ownership/review.
- Enable audit visibility for rule changes and bypass events.

Required check names must be taken from actual stable CI job names after the Engineering/Validation pipelines exist. This document intentionally does not invent check names or claim they are already enforced.

Until an authorized administrator configures and verifies these controls, branch governance remains NOT ENFORCED. A policy document or green workflow alone does not provide branch protection.

## 9. Integration gates

A PR is BLOCKED if any of the following is true:
- base branch or base SHA is not the authorized target;
- workstream ownership or capability traceability is missing;
- a dependency edge lacks an approved contract and authorization;
- a cycle or hidden dependency channel is introduced;
- public contract compatibility is unreviewed;
- tests are missing, weakened, skipped, or not run on the exact candidate;
- safety, security, lifecycle, recovery, or failure behavior is unproven for the change;
- independent review or required checks are absent;
- target-platform evidence is required but unavailable;
- the change includes out-of-scope Android or order-execution capability;
- the author or reviewer claims PASS based only on documentation, branch existence, mocks, or unrelated CI.

No gate may be bypassed by relabeling, moving files, splitting commits, changing branch names, or converting a failure into a warning.

## 10. Current-state disposition

| Item | Current disposition at the 2026-12-16 pre-amendment snapshot |
|---|---|
| `development` as integration base | RECOMMENDED; owner approval pending |
| Ten feature refs | All remain at the common development SHA; no independent implementation commits proven |
| Documentation branch | Dedicated documentation authoring line; 78 commits ahead of development; not a feature base |
| Python reconciliation branch | Separate documentation-only branch based on development; not integrated into the documentation branch |
| Amendment branch | Created from the documentation branch; no ref movement or merge performed |
| Branch count | 15 refs, including ten feature refs and five non-feature refs |
| PR inventory | 0 returned by the all-states collection |
| Actions runs | 0 returned; no workflow execution evidence |
| Ruleset inventory | Empty |
| Branch protection | Branch listing reported `protected=false` for all 15 refs; direct `main` protection read was denied (HTTP 403), so full admin state is BLOCKED |
| Enforcement | NOT VERIFIED / NOT ENFORCED |
| Package mapping | Not authorized by branch governance |
| Implementation readiness | Still governed by PH-01 dependency and acceptance gates |

## 11. Approval record required

Before this proposal becomes approved policy, the repository owner must explicitly approve:
1. `development` as the sole shared integration base for current-release workstreams;
2. feature PRs targeting `development` and release integration targeting `main`;
3. documentation PRs targeting `development` while keeping the documentation authoring branch separate;
4. the review, merge, protection, and no-force-push rules in this document.

Until that approval and the actual GitHub enforcement readback are recorded, this document remains PROPOSED and must not be represented as active protection.
