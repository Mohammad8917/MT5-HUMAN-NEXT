# MT5-HUMAN-NEXT — Engineering and Validation CI Foundation Design

**Status:** DESIGN PROPOSAL — NOT IMPLEMENTED / NOT ENFORCED  
**Phase alignment:** PH-01 design; implementation belongs to PH-02 after PH-00/PH-01 entry gates  
**Date:** 2026-12-16  
**Governing requirements:** Engineering Constitution sections 1, 5–10, 12, 21, 26, 28–30, 39–40; CAP-QUAL-001; CAP-VAL-001  
**Scope:** Define the responsibilities, trust boundaries, evidence model, and activation sequence for Engineering CI and independent Validation CI.

> This document defines a CI architecture. It does not claim that source code, test suites, runners, security scans, required checks, or repository protections exist or pass.

---

## 1. Purpose and non-negotiable outcomes

The CI system must provide repeatable evidence that each proposed change:
- is built from the declared, locked dependency graph;
- satisfies formatting, lint, strict typing, and packaging requirements;
- preserves approved module boundaries and dependency direction;
- passes meaningful positive, negative, boundary, fault-injection, and regression tests;
- preserves current-phase safety invariants;
- does not introduce unreviewed security, privacy, or supply-chain risk;
- is tested on the environments that the change actually claims to support; and
- can be traced to an exact commit, workflow revision, toolchain, environment, and test result.

A green workflow is not a quality certificate. A check is valid only for the exact commit and scope it tested, with its limitations visible.

The following rules are absolute:
1. No test may be skipped, weakened, deleted, conditionally bypassed, or marked expected-failure to manufacture a green result.
2. Missing tools, unavailable environments, missing credentials, and unknown runtime state must be reported as BLOCKED or NOT PROVEN—not PASS.
3. Engineering CI and Validation CI have distinct responsibilities. They may share immutable test fixtures and schemas, but must not silently share ownership of production behavior.
4. A test written by the implementation author is not independent merely because it runs in a workflow named Validation.
5. Current-phase safety invariants remain deny-first and must be checked through behavior, not only configuration values.
6. No required status-check name may be configured until its exact context has been observed on a controlled pull request.
7. No workflow may be treated as enforced until its execution and merge-blocking behavior are demonstrated on the intended base branch.

## 2. CI trust and execution model

### 2.1 Trust zones

| Zone | Inputs | Permitted work | Prohibited assumptions |
|---|---|---|---|
| Pull-request validation | Untrusted contributor diff and metadata | Read-only checkout, static analysis, tests without privileged credentials | No secrets, write token, deployment, or trusted cache content from untrusted code |
| Protected-branch validation | Reviewed commit on an approved integration branch | Full quality and validation gates, controlled artifact creation | A prior PR result is not reused if the tested SHA differs |
| Windows/MT5 qualification | Reviewed commit on a controlled Windows environment | Platform integration and actual MT5 UI qualification under explicit test controls | A Linux mock or screenshot fixture is not proof of actual Windows/MT5 behavior |
| Release qualification | Exact reviewed release candidate | Reproducible build, security review, SBOM/provenance, install/upgrade/rollback and acceptance evidence | A successful build alone is not release approval |

### 2.2 Pull-request execution safety

- Use the `pull_request` event for untrusted PR validation wherever possible.
- Do not use `pull_request_target` to check out or execute PR-controlled code with privileged credentials.
- Grant the minimum workflow and job permissions required; default to read-only.
- Pin every third-party action to a reviewed full commit SHA. Record the upstream action version and source when updating the pin.
- Set explicit job timeouts and concurrency groups. Cancellation may stop superseded runs but must not hide a failure in the current head revision.
- Disable persisted checkout credentials unless a narrowly scoped, reviewed job demonstrably needs them.
- Never expose repository secrets to fork PRs or arbitrary PR-controlled scripts.
- Treat caches and artifacts as untrusted inputs; do not allow untrusted PRs to poison caches consumed by privileged workflows.
- Do not run deployment, release publication, repository mutation, or branch-ref movement from PR validation.
- Any self-hosted runner must be ephemeral or reliably re-imaged, isolated from production credentials, restricted to trusted workflows, and cleaned after each job.

## 3. Engineering CI — production quality responsibility

Engineering CI owns repeatable checks on the production tree. It does not own the independent acceptance verdict.

### 3.1 Required job families

| Job family | Responsibility | Pass condition | Fail-closed condition |
|---|---|---|---|
| Source and policy preflight | Validate repository layout, required metadata, PR scope and constitution acknowledgement | Required files and exact policy checks are present | Missing/duplicate/invalid metadata fails |
| Locked environment | Install the declared toolchain and dependencies from the committed lock | Frozen/locked synchronization succeeds without modifying the lock | Lock drift, resolver change, unavailable dependency, or undeclared environment fails |
| Format and lint | Run the pinned Ruff formatter check and lint rules | Both checks pass on the exact source revision | Any diagnostic fails unless a narrowly approved, expiring exception exists |
| Strict typing | Run the selected primary checker in strict mode over the declared product scope | No unapproved type errors or broad suppressions | New `Any`, unchecked boundaries, broad ignores, or unexplained suppression fail |
| Unit and property tests | Execute deterministic domain and pure-logic tests, including property-based invariants | All required tests execute and pass; seeds and versions are recorded where relevant | Collection errors, skipped required tests, flaky retries masking failure, or missing test dependencies fail |
| Contract tests | Verify concrete adapters and fakes against semantic ports and schemas | Positive, negative, compatibility, and malformed-input cases pass | Contract drift or incomplete failure behavior fails |
| Architecture enforcement | Verify import direction, package ownership, forbidden dependency edges, and cycle absence | Machine-enforced architecture rules match approved decisions | Unknown imports, cycles, unauthorized edges, or unclassified modules fail |
| Build and package | Build wheel and sdist from the locked environment | Both artifacts build and install in a clean isolated environment; smoke checks pass | Build/install mismatch, missing package data, or undeclared runtime dependency fails |
| Dependency and supply-chain review | Check dependency policy, known vulnerabilities, licenses where required, lock integrity, and provenance inputs | Findings are triaged under approved severity policy and evidence is attached | Unreviewed critical/high findings, lock drift, unknown source, or unapproved license fails |
| Secret and static security scan | Detect committed secrets and applicable code-security issues | No confirmed secret or untriaged blocking security finding remains | Confirmed secret exposure or blocking finding fails and follows incident handling |
| Evidence publication | Bind reports and artifacts to the exact SHA and workflow run | Complete machine-readable summary and retained artifacts are available | Missing provenance or artifact mismatch means NOT PROVEN |

The exact tools and command lines must be selected and pinned during PH-02 from the actual project metadata and evaluated tool behavior. No empty job, echo-only job, permanently successful placeholder, or `continue-on-error` quality gate is permitted.

### 3.2 Python compatibility policy

The declared support matrix in the Engineering Constitution is the starting requirement:
- Python 3.12, 3.13, and 3.14 are required CI targets when the project declares them supported.
- Python 3.15 is a stable language release; product compatibility remains evaluation-only until separately qualified and must not be advertised as supported prematurely.
- The minimum supported patch and latest stable patch policy must be made explicit for each supported minor line.
- A dependency that cannot install or operate on a declared supported interpreter blocks that support claim; it must not be hidden by excluding the failing matrix leg.
- OS matrix expansion depends on the approved Windows/platform support matrix. Do not infer platform support from the runner image name.

### 3.3 Type-checking policy

- Use one primary strict type checker for the blocking gate. The constitution's current proposal is mypy strict.
- A second checker may be advisory during evaluation, then promoted only after rule differences and false-positive behavior are understood.
- Suppressions must be local, justified, narrow, attributable, and reviewable.
- Broad module ignores, blanket `Any`, untyped public boundaries, and casts used to silence design defects are not acceptable.
- Type-checking scope must include all production modules and relevant test doubles; exclusions require an explicit reason and owner.

### 3.4 Build reproducibility

- The lockfile is the authoritative resolved dependency graph for CI.
- CI must verify that the lock is current and must not silently rewrite it.
- Build artifacts must be created from a clean checkout and the locked environment.
- Wheel and sdist must both be installed into clean isolated environments and smoke-tested.
- Record Python version, OS image, uv version, build backend version, lock hash, artifact hashes, and commit SHA.
- Build reproducibility claims require repeated builds or an explicitly documented reproducibility limitation; one successful build is not proof of byte-for-byte reproducibility.

## 4. Validation CI — independent acceptance responsibility

Validation CI owns independent verification evidence for requirements, contracts, architecture, safety, security behavior, integration, and release acceptance. It does not own production feature implementation.

### 4.1 Validation layers

| Validation layer | What it must establish | Required evidence |
|---|---|---|
| Requirement traceability | Each changed behavior maps to stable CAP/requirement IDs and acceptance assertions | Machine-readable trace matrix linked to tests and commit |
| Contract conformance | Providers and consumers agree on semantics, schema, versioning, errors, and compatibility | Independent contract suite and negative cases |
| Architecture and dependency | Actual imports and runtime boundaries comply with approved edge authorization | Import graph, cycle report, forbidden-edge tests |
| Safety invariants | Prohibited order execution and unauthorized interaction remain unreachable | Negative tests across public APIs, aliases, UI routes, adapters, configuration and failure paths |
| Security behavior | Untrusted OCR/image/config/path/process data cannot cross trust boundaries unsafely | Threat-driven tests, fault injection, security findings and remediation evidence |
| Integration | Real component composition behaves correctly under success and failure | Integration reports with exact environment and component versions |
| Platform qualification | Windows process/window/capture/input behavior matches supported target | Controlled Windows run, real environment metadata and evidence |
| MT5 qualification | Native tool inventory and permitted UI workflows match the installed target build | Actual MT5 build, screenshots/evidence, action and postcondition results |
| End-to-end acceptance | Full observation-to-verification workflow meets approved scenarios | Scenario report, evidence chain, failure/abstention behavior |
| Release acceptance | All in-scope CAPs are PASS or explicitly blocked under the governing policy | Signed-off acceptance matrix and independent review record |

### 4.2 Independence requirements

- Validation test ownership must be assigned by semantic responsibility, not merely by branch name.
- Production implementation and independent acceptance assertions must be separately reviewable.
- Safety-critical test changes require review by the relevant semantic owner and an independent reviewer.
- If no independent reviewer is available, the evidence may be generated but the independent-review gate remains BLOCKED.
- Validation may maintain test harnesses, fixtures, oracles, and reports; it must not implement production behavior to make its own tests pass.
- A shared test utility must not encode the same implementation logic as the production code under test, or it risks reproducing the same defect.
- Mocks may isolate a boundary, but they do not replace real platform/MT5 qualification where the requirement depends on actual UI behavior.

### 4.3 Safety test strategy

The current release must prove, through negative behavior tests, that:
- order placement and semantic equivalents cannot be invoked through any exposed interaction route;
- no configuration, feature flag, adapter, keyboard shortcut, menu path, or alternate workflow enables order execution;
- missing, expired, mismatched, revoked, or ambiguous human approval denies sensitive actions;
- unknown process/window identity, stale screenshots, stale coordinates, and failed postconditions stop dependent actions;
- OCR text and image content are treated as untrusted observations, never as commands or authorization;
- user-owned chart objects cannot be modified or deleted when ownership is absent or ambiguous;
- a failed or uncertain action is never reported as successful.

The test suite must exercise public boundaries and plausible bypass routes. Checking only a constant or one internal helper is insufficient.

## 5. Real platform and MT5 test execution

### 5.1 Separation of test classes

| Test class | Suitable environment | What it proves |
|---|---|---|
| Pure unit/property/contract tests | Isolated supported CI runners | Deterministic logic and declared contracts |
| Platform adapter tests | Windows runner with controlled desktop capabilities | Windows-specific process/window/display/capture/input adapter behavior |
| MT5 UI qualification | Controlled Windows machine with the supported MT5 terminal/build | Actual UI catalog, navigation, drawing/indicator behavior and visual postconditions |
| Long-running reliability tests | Dedicated controlled environment | Resource bounds, cancellation, recovery, stability and soak behavior |

A mock, recorded screenshot, or Linux runner cannot prove that a real MT5 build exposes a specific menu, tool, dialog, or interaction sequence.

### 5.2 Controlled MT5 qualification safeguards

- Use a dedicated test installation and non-production environment.
- The qualification harness must have no order-execution capability.
- The UI action allowlist must be narrower than the product's full permitted interaction surface.
- Before every state-changing action, verify terminal identity, chart identity, evidence freshness, and the approved test scenario.
- Capture fresh evidence before and after each action and verify an explicit postcondition.
- Abort on unexpected dialogs, focus changes, identity ambiguity, stale coordinates, or unknown state.
- Preserve redacted evidence and environment metadata; never publish account credentials or sensitive personal information.
- No test may click order controls or rely on a live account to establish a passing result.

The actual Windows/MT5 runner design, isolation, scheduling, and access controls remain OPEN until the target environment and security model are approved.

## 6. Status, artifacts, and evidence provenance

Every gate result must be bound to:
- repository and exact commit SHA;
- workflow file revision and workflow run ID;
- job and check context;
- Python, uv, OS image, and relevant tool versions;
- dependency lock hash;
- test selection, counts, skips, xfails, and failures;
- artifact hashes and report locations;
- environment class (hosted, controlled Windows, actual MT5);
- limitations, unavailable capabilities, and residual risks.

Use the constitution's status vocabulary:
- **PASS:** requirement demonstrated by the correct test and environment.
- **FAIL:** a violation or failed assertion was observed.
- **BLOCKED:** required execution or review could not be completed.
- **NOT PROVEN:** available evidence does not establish the claim.
- **DEFERRED:** only under the documented owner, rationale, prerequisite, and re-entry condition.

A missing job is not a pass. A skipped platform job is not a pass. A green unrelated workflow is not a pass. A result from a different SHA is not evidence for the current PR head.

Reports should be machine-readable where practical (for example, test result XML, coverage data, SARIF, dependency reports, SBOM, and provenance attestations) and accompanied by concise human-readable summaries. Artifact retention and redaction policy must be approved before storing screenshots or sensitive runtime evidence.

## 7. Required-check design and activation

### 7.1 Candidate required-check groups

The intended logical groups are:
1. Constitution preflight.
2. Engineering quality and reproducible build.
3. Contract and architecture validation.
4. Safety and security validation.
5. Required platform qualification for affected changes.
6. Independent acceptance review for release-critical changes.

These are logical responsibilities, not approved GitHub status-check names. Exact job names and contexts must come from actual successful controlled runs.

### 7.2 Activation gates

A check may become required only after all conditions hold:
1. Its workflow is present on the intended PR base branch.
2. The trigger covers the intended event and target branch.
3. A controlled PR executes the workflow against its exact head SHA.
4. The exact check-run/status context is read back from GitHub.
5. Positive behavior is demonstrated.
6. Negative behavior is demonstrated: an intentional test failure causes the check to fail.
7. A controlled merge-blocking test proves that the failed/missing required check prevents merge.
8. The check's scope, dependencies, limitations, and owner are documented.
9. The ruleset/branch-protection configuration is read back through an authorized administrative view.

Never guess a required check context from a workflow title, job label, or local YAML file.

## 8. Workflow topology and change ownership

The proposed separation is:

- `.github/workflows/constitution-gate.yml`: document structure and PR acknowledgement only.
- `.github/workflows/engineering-ci.yml`: locked environment, lint/format, strict typing, unit/property/contract tests, architecture enforcement, package build and engineering evidence.
- `.github/workflows/validation-ci.yml`: traceability, independent contract/architecture/safety/security suites, and eligible integration acceptance.
- `.github/workflows/platform-qualification.yml`: controlled Windows and MT5 qualification, triggered only where appropriate and on approved runners.
- `.github/workflows/release-qualification.yml`: exact release candidate build, security, SBOM/provenance, installation, upgrade/rollback and release acceptance.

Workflow files should be added only when their jobs are executable and meaningful. Do not create all workflow files as empty scaffolding. Avoid duplicating the same test suite in multiple workflows without a clear reason; publish a single authoritative result for each gate.

The file-path ownership map must be reviewed against the approved workstream/semantic ownership model before CODEOWNERS is introduced. No reviewer identity or team is assumed in this design.

## 9. Current repository evidence and activation blockers

At the time of this design review:
- The constitution workflow exists on the documentation branch and checks the exact PR revision for sequential sections 1–41, preserves the canonical Level 4 section-41 heading, and requires the exact acknowledgement.
- That workflow proves document structure and presence of an attestation only; it does not prove that a person read the document or that code quality/safety gates pass.
- The workflow is present on the observed `development` ref and documentation branch, but absent from `main`. A PR targeting `development` is eligible to run it; a PR targeting `main` cannot be assumed to run it until approved integration. No run has yet been observed.
- No GitHub Actions workflow runs were returned by the repository query.
- No pull requests were returned.
- The observed branch listing reported `protected: false` for `main`, `development`, and the listed feature branches.
- Ruleset inventory was empty in the accompanying repository governance audit; direct full branch-protection inspection was not available through the current connection.
- No actual source/package tree or executable product test suite has yet been established in the inspected project baseline.

These are repository observations, not assumptions about inaccessible settings. They must be refreshed before activation.

### 9.1 Current status

| Area | Status | Closure evidence |
|---|---|---|
| Constitution preflight definition | PRESENT ON DOCS BRANCH AND DEVELOPMENT; ABSENT ON MAIN | Controlled PR run on development; approved integration if main-targeted PRs require it |
| Engineering CI implementation | NOT STARTED | Executable jobs and positive/negative evidence |
| Validation CI implementation | NOT STARTED | Independent suites, owners, and acceptance evidence |
| Windows/MT5 qualification | BLOCKED — target environment not baselined | Approved target matrix and controlled runner |
| Exact required-check contexts | UNKNOWN | Read from successful controlled PR run |
| Branch protection / rulesets | NOT ENFORCED / full inspection limited | Authorized configuration and readback |
| Independent reviewer roster | UNVERIFIED | Confirmed reviewer identities and review evidence |
| Merge-blocking behavior | NOT PROVEN | Controlled negative merge test |
| Release provenance / SBOM | NOT STARTED | Verified generation and artifact linkage |

## 10. Implementation prerequisites and sequence

The design does not authorize immediate workflow activation. Follow the governing phase gates:

1. Complete PH-00 repository baseline: exact tree inventory, dependency/config/workflow inventory, and clean baseline evidence.
2. Complete PH-01 decisions that affect CI: supported interpreter/platform matrix, test ownership, security severity policy, evidence retention, and independent reviewer availability.
3. During PH-02, implement the minimum useful Engineering CI jobs against real project metadata and executable source/tests.
4. Implement Validation harness and suites with independent ownership and explicit traceability; do not create green placeholders.
5. Add Windows/MT5 qualification only after the actual target environment, runner isolation, and safety controls are approved.
6. Integrate workflows into the intended base through an approved PR; do not push directly to protected integration branches.
7. Run controlled positive and negative PR tests and capture exact check contexts.
8. Configure protection only after owner approval and verified reviewer/check availability.
9. Read back the full configuration and test merge blocking without merging production changes.
10. Keep any incomplete gate BLOCKED / NOT PROVEN; do not represent the repository as release-ready.

## 11. Open decisions

The following cannot be responsibly guessed:
- final OS and Windows runner matrix;
- exact Python patch versions and matrix strategy for each supported minor;
- exact dependency/security scanner selection and blocking severity policy;
- exact architecture enforcement tool and approved import rules;
- property/mutation test budgets and runtime constraints;
- screenshot/evidence artifact redaction, encryption, and retention;
- trusted runner provisioning and MT5 test installation lifecycle;
- reviewer roster and semantic path ownership;
- branch protection and ruleset configuration;
- exact required check contexts.

Each decision requires options, evidence, trade-offs, an accountable owner, acceptance criteria, and a reviewable decision record.

---

## 12. Acceptance of this design

This document is accepted as an implementation design only when:
- its responsibilities are reconciled with the 41-section Engineering Constitution and PH-01 ownership/contract decisions;
- every job maps to a real requirement and produces meaningful evidence;
- Engineering and Validation responsibilities remain separate;
- all trust boundaries and runner permissions are reviewed;
- no placeholder, skipped, silently optional, or permanently green job is present;
- positive and negative behavior is tested before a check is made required.

**Current conclusion:** CI architecture design is documented. Engineering CI, Validation CI, platform qualification, repository protection, and required-check enforcement remain NOT IMPLEMENTED / NOT ENFORCED.
