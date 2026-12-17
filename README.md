# MT5-HUMAN-NEXT

> **MANDATORY ENGINEERING PRE-FLIGHT — READ BEFORE ANY WORK**
>
> The canonical governing document is **[MT5-HUMAN-NEXT — Engineering Constitution 2026 (41 Sections)](docs/ENGINEERING_CONSTITUTION_2026.md)**.
>
> Every contributor, reviewer, coding agent, and automation must read and check the complete current 41-section document before planning, copying/transferring code, editing files, running implementation work, or approving a change. Confirm that the document contains sections **1 through 41**, review the requirements relevant to the proposed change, and verify compliance with its safety boundaries, phase order, acceptance gates, and change-control rules.
>
> **If the constitution has not been fully checked, work must not start or proceed.** If a proposed change conflicts with it, stop and resolve the conflict through an explicitly approved constitution update. A passing CI run or README review does not replace this mandatory check.

>
> **Automated pull-request gate:** `.github/workflows/constitution-gate.yml` verifies that the exact PR revision contains all 41 sequential constitution sections and that the PR description includes the required checked acknowledgement. The PR template supplies the acknowledgement checkbox. This is a mandatory attestation gate, not proof that a human truly read the document. Repository branch rules must mark **Constitution preflight (41 sections)** as a required status check to prevent merging around a failed or missing check.


**A safety-first, visual-only intelligence system for MetaTrader 5.**

> **Project status: Engineering Constitution v0.6.4 and Branch Governance policy are approved by the repository owner. Product implementation has not started in this repository.**
>
> Owner approval adopts the governing policy documents; it does not close PH-00/PH-01 readiness items, authorize implementation, or prove executable capabilities. A documented capability is not evidence that it has been implemented, tested, or released.

## Project overview illustration

![MT5-HUMAN-NEXT project overview](docs/assets/project-overview.svg)

*Concept illustration only; it does not represent a running application or implemented capabilities.*

## Overview

MT5-HUMAN-NEXT is being designed to inspect and understand a MetaTrader 5 chart through the visible desktop interface available to a human operator. Its intended workflow combines desktop/window identity checks, continuous visual capture, image processing, OCR and computer vision, chart-state interpretation, and carefully authorized interaction with MT5's own chart tools.

The system is intended to identify what is visibly present on the active chart, determine which supported analysis or drawing tools are appropriate, and maintain verified chart annotations as the visible chart changes. It must abstain when visual evidence is insufficient or ambiguous.

The project is being engineered as a dependable, auditable application—not as an unrestricted trading bot.

## Non-negotiable safety and scope boundaries

For the current product phase:

- **Visual-only observation:** use information visible in the MT5 desktop/chart interface.
- **No MT5 Python API and no MQL5 bridge.**
- **No external market-data feeds or APIs** as a substitute for chart evidence.
- **No automated order execution:** automated_order_execution = false.
- **Human authorization is required** for permitted desktop interactions: human_confirmation_required = true.
- Buy, sell, close, modify, new-order, one-click trading, and equivalent order-execution actions are prohibited in this phase.
- The application must not provide trading recommendations or make investment decisions.
- Uncertain chart identity, stale screenshots, poor image quality, ambiguous anchors, failed verification, or unexpected UI state must cause a safe stop or abstention—not a guessed action.
- The application must not delete or alter user-created chart objects without explicit authorization. It may manage only objects it can reliably identify as its own and verify as invalid.

These restrictions are product requirements and must be enforced in code, tests, and runtime policy. Documentation alone is not enforcement.

## Intended capabilities

The target product is planned to include the following capabilities, subject to implementation and acceptance testing:

1. **MT5 desktop identity and control** — verify the terminal process, executable, window identity, focus, geometry, and display state before interaction.
2. **Continuous visual observation** — capture the active MT5 window, detect unchanged or duplicate frames, and manage buffering, backpressure, and capture failures.
3. **Visual chart understanding** — identify chart identity and viewport; localize chart regions, axes, candles, visible objects, and relevant anchors with measurable confidence.
4. **Chart-state classification** — interpret visible conditions such as directional movement, consolidation, breakout attempts, pullbacks, volatility changes, compression, and ambiguous conditions.
5. **Tool and indicator inventory** — discover and validate the tools and indicators actually available in the installed MT5 terminal/build rather than assuming a fixed catalog.
6. **Context-aware tool selection** — select the minimum sufficient supported drawing or analysis tools for the visible chart state; abstain when evidence or anchor quality is inadequate.
7. **Drawing and object lifecycle** — create, identify, verify, maintain, and—when safely authorized—correct or remove only system-owned chart objects.
8. **Chart-change resilience** — invalidate and recompute screen coordinates after symbol, timeframe, zoom, scroll, DPI, window, or layout changes.
9. **Evidence and auditability** — retain traceable observations, decisions, authorization records, and verification outcomes under a versioned storage policy.
10. **Operational reliability** — provide controlled startup/shutdown, cancellation, timeouts, recovery, diagnostics, and safe failure behavior.

The intended tool catalog includes MT5 line, channel, shape, Fibonacci, Gann, Elliott, marker, text, and other supported chart-object families, plus separately inventoried indicators. Actual coverage and availability must be established against the installed terminal; listing a tool here is not evidence that it is implemented.

## Architecture principles

The engineering constitution defines a modular-monolith approach with clear boundaries between domain logic, application workflows, desktop/MT5 adapters, visual perception, chart reasoning, interaction authorization, storage, and diagnostics.

Key principles include:

- Explicit contracts, typed data, and documented invariants between modules.
- Least privilege and deny-by-default interaction policy.
- Evidence-based confidence and independently verifiable postconditions.
- Versioned database schemas, migrations, and recoverable persistence.
- UTC-aware timestamps and explicit timezone presentation.
- Deterministic, reproducible dependency management with uv and a committed lockfile.
- Strict linting, type checking, meaningful tests, architecture checks, security review, and CI evidence.
- No placeholder implementations, silent feature omissions, disabled tests, weakened assertions, or undocumented scope changes.
- Every implementation change must trace to a requirement/capability, acceptance criteria, tests, and a recorded checkpoint.

New dependencies must be justified by a concrete requirement and reviewed for security, licensing, compatibility, maintenance, and supply-chain risk. Future hypothetical features are not a reason to add dependencies now.

## Implementation status

This repository is currently at the **documentation and planning stage**.

- Engineering constitution: available.
- Sequential implementation roadmap: documented as phases PH-00 through PH-18.
- Product code in this repository: **not yet implemented**.
- Runtime capabilities: **not yet demonstrated here**.
- Release/package: **not available**.
- Independent product evaluation: **not yet performed**.

The first execution phase is PH-00: establish this repository's own immutable baseline, finalize product requirements and capability IDs, inventory its own dependencies and workflows, define the target-environment evidence plan, and record all unknowns before implementation.

MT5-HUMAN-NEXT is a greenfield product. Only implementation, active tests, and reproducible evidence produced within this repository and its supported target environments can establish a capability.

## Roadmap

The implementation roadmap is dependency-ordered and checkpoint-gated:

| Phase | Focus |
|---|---|
| PH-00 | Independent project baseline and requirements freeze |
| PH-01 | Requirements, capability map, acceptance criteria, threat model, test strategy |
| PH-02 | Build system, quality tooling, reproducible CI |
| PH-03 | Domain contracts, ports, composition root, architecture boundaries |
| PH-04 | Configuration, safety policy, lifecycle, cancellation, timeouts |
| PH-05 | Storage, migrations, transactions, evidence, backup and restore |
| PH-06 | Desktop and MT5 process/window identity |
| PH-07 | Continuous capture, buffering, deduplication, backpressure |
| PH-08 | Image processing, OCR, localization, confidence |
| PH-09 | Chart identity, viewport, coordinate transforms |
| PH-10 | Visual chart-state classification |
| PH-11 | Tool/indicator catalog and context-aware selection |
| PH-12 | Drawing geometry and chart-object lifecycle |
| PH-13 | Indicator lifecycle |
| PH-14 | Planning and human-authorized interaction |
| PH-15 | End-to-end workflows, operations, recovery, diagnostics |
| PH-16 | Advanced tools and quality improvements |
| PH-17 | Hardening and PC release readiness |
| PH-18 | Independent evaluation |

A phase is not complete because its files exist or its code has been written. It must pass its defined acceptance gate with evidence. Failed or blocked work remains visible and must not be relabeled as complete.

## Future work (not part of the current implementation)

The architecture reserves room for later evaluation of:

- An installable Windows/PC application and a future Android application.
- Optional Telegram and Email integrations.
- Secure account and password recovery.
- A separately governed automated-trading phase, considered only after the current product is completed and independently evaluated.

**None of these future capabilities is implemented or enabled by this repository.** They must not expand the current phase implicitly. Any remote PC–Android control would require a separately reviewed secure gateway, device-level authorization, encryption, revocation, and auditability. External communication integrations must be opt-in and must not become trading-command channels.

Automated trading, if ever pursued, requires a separate explicit decision, threat and risk review, architecture, authorization model, and independent acceptance process. It is not an automatic consequence of completing this project.

## Documentation

- [Engineering Constitution and Implementation Roadmap](docs/ENGINEERING_CONSTITUTION_2026.md)

The constitution is the canonical source for detailed requirements, architecture decisions, safety constraints, phase gates, and governance. If this README and the constitution differ, the constitution governs; update this README as part of the same approved documentation change.

## Contribution and change control

Work must follow the repository's approved branch and pull-request process.

- Do not commit directly to main for implementation work.
- Do not merge a pull request without explicit approval from the project owner.
- Keep each change within its authorized scope and link it to roadmap phases and acceptance criteria.
- Preserve failing tests as visible failures; fix root causes rather than suppressing checks.
- Record test commands, results, environment, commit SHA, and known limitations.
- Do not claim completion without reproducible evidence.

## Current release statement

**There is no production-ready MT5-HUMAN-NEXT application in this repository yet.** This README describes the proposed target and current documented plan, not a claim of implemented functionality.
