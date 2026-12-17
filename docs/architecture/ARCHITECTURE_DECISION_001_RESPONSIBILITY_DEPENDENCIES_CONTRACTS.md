# MT5-HUMAN-NEXT — Architecture Decision 001: Responsibility, Dependencies and Contracts

**Status:** Approved architectural principle  
**Decision date:** 2026-12-16  
**Repository:** `Mohammad8917/MT5-HUMAN-NEXT`  
**Decision branch:** `docs/engineering-constitution-2026`  
**Related governing document:** `docs/ENGINEERING_CONSTITUTION_2026.md` (version 0.6.4; 41 sections; approved by the repository owner on 2026-12-17; approved baseline content SHA: `55005b5c393190ab280eaee6669ca4a565fba0e1`). This approval establishes the governing engineering baseline only; it does not authorize implementation.

## 1. Decision

MT5-HUMAN-NEXT shall use a modular architecture with independently owned responsibilities, explicit technical boundaries, minimal and controlled dependencies, explicit versioned contracts, and no dependency cycles.

The architecture shall distinguish domain capabilities from infrastructure, platform-specific implementations, and cross-cutting validation. The number and size of modules shall follow actual responsibility and complexity; artificial fragmentation is prohibited.

## 2. Mandatory responsibility rules

1. Every capability has exactly one accountable owner.
2. Every module has one cohesive primary responsibility. Closely related implementation details may remain together when separation would add indirection without improving cohesion, isolation, or testability.
3. Unrelated responsibilities must not be combined merely to reduce file or module count.
4. A branch or team must not take ownership of another domain's implementation details.
5. Ownership includes the public contract, implementation boundary, tests, operational behavior, and documented failure modes for the owned capability.
6. Cross-cutting concerns must have explicit ownership and integration rules; they must not become an excuse for duplicate implementations.

## 3. Mandatory dependency rules

1. Dependencies must be explicit, justified, directional, and traceable.
2. Dependency cycles are forbidden.
3. A module must not depend on another module's private implementation details.
4. Cross-module collaboration should use stable contracts (for example Python Protocols, typed interfaces, immutable domain messages, or documented events) where that reduces coupling.
5. Dependency inversion shall be applied where it protects a meaningful boundary; abstractions must not be introduced mechanically.
6. Platform and infrastructure details must remain behind appropriate ports/adapters or equivalent boundaries.
7. Dependency direction and permitted imports must be testable by automated architecture tests.
8. No distributed service, process, or network boundary is implied by a module or Git branch. A modular monolith is acceptable unless measured requirements justify distribution.

## 4. Mandatory communication-contract fields

Before implementation or cross-domain integration, each public boundary must specify, as applicable:

| Contract concern | Required definition |
|---|---|
| Inputs | Types, schema, validation, limits, units, and preconditions |
| Outputs | Types, semantics, invariants, and postconditions |
| Errors | Typed/known failures, retryability, and fail-closed behavior |
| Ownership | Authoritative owner, mutability, lifecycle, and data retention |
| Security | Authorization, trust boundary, sensitive data, and prohibited operations |
| Runtime | Timeout, cancellation, concurrency, ordering, and resource ownership |
| Compatibility | Versioning, compatibility policy, and deprecation/migration rules |
| Observability | Structured diagnostics, correlation identifiers, and audit evidence where required |
| Verification | Contract tests, negative tests, integration tests, and acceptance evidence |

Not every field requires a network/API schema. The contract must match the actual communication mechanism.

## 5. Four architectural levels

1. **Product/system:** MT5-HUMAN-NEXT as a whole, its system boundaries, safety invariants, and operational constraints.
2. **Architectural domains:** cohesive domain capabilities and separately governed infrastructure, platform, and validation concerns.
3. **Modules:** implementation units inside a domain, with explicit ownership and import/API boundaries.
4. **Executable components:** classes, functions, protocols, adapters, repositories, and other concrete implementation elements.

The four levels describe architecture, not mandatory deployment units.

## 6. Git branches are not architectural domains

A Git branch is a collaboration and change-management boundary; it is not automatically a bounded context, module, package, service, or deployment unit.

The ten existing feature branches are workstreams only. Their eventual mapping to architectural domains must be decided after responsibility analysis. In particular:

- domain capabilities must be distinguished from platform implementations;
- engineering/infrastructure responsibilities must be distinguished from product-domain behavior;
- validation is cross-domain and must not silently become the owner of production functionality;
- Windows and Android are platform concerns with explicitly defined integration contracts, not assumed peers of every domain capability;
- no branch may duplicate a capability merely because its name overlaps another branch.

## 7. Required design gate before implementation

For every proposed module, capability, or cross-domain change, record:

1. responsibility and explicit non-responsibilities;
2. single accountable owner;
3. public inputs, outputs, errors, and lifecycle;
4. allowed and forbidden dependencies;
5. data and resource ownership;
6. security and failure behavior;
7. contract and architecture tests;
8. integration sequence and acceptance evidence.

If any required boundary is unclear, implementation must not begin. Resolve the ownership or contract ambiguity first. Do not invent abstractions or split modules solely to satisfy a diagram.

## 8. Architecture quality gates

A change is not accepted solely because unit tests pass. Relevant evidence must include:

- automated checks for forbidden imports and dependency cycles;
- contract tests for public boundaries;
- tests for invalid input, failure, timeout, cancellation, and unauthorized operations where applicable;
- proof that data/resource ownership is unambiguous;
- integration tests at the actual boundary;
- review that the change preserves the governing constitution and current product safety restrictions.

Tests must not be deleted, weakened, skipped, or marked expected-failure to satisfy these gates.

## 9. Consequences and constraints

This decision permits a modular monolith and does not require microservices, separate repositories, separate processes, or one service per branch. It allows module boundaries to evolve when evidence demonstrates that cohesion, independent change, fault isolation, security, or deployment needs justify the change.

This decision does not define the final ownership map for the ten feature branches. That mapping is a subsequent architecture task and must be documented separately before implementation.

## 10. Governance

This decision supplements and does not override `docs/ENGINEERING_CONSTITUTION_2026.md`. In case of conflict, stop the affected work and resolve the conflict through the constitution's approved change-control process. The governing 41-section preflight remains mandatory.
