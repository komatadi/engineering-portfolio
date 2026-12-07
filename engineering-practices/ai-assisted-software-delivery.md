# Engineering Practice — AI-Assisted Software Delivery & Governance

## Objective

Use AI coding agents to accelerate delivery while keeping requirements, architecture, security, verification and release accountability human-owned.

This practice has evolved through hands-on platform and data-integration projects. The emphasis is on explicit decisions and reproducible evidence, rather than the volume of code generated.

## Delivery model

```mermaid
flowchart TD
    A["Discover: objectives and user journeys"] --> B["Decide: architecture, contracts and risks"]
    B --> C["Plan: bounded work package and acceptance criteria"]
    C --> D["Implement: AI-assisted engineering"]
    D --> E["Review: independent review and conformance"]
    E --> F["Verify: CI, database and journey tests"]
    F --> G["Accept: human review and UAT"]
    G --> H["Release: explicit environment approval"]
    E -->|"Material gap found: targeted remediation"| D
```

## Principles and controls

| Stage | Engineering practice |
|---|---|
| Research and specification | Define user journeys, scope, constraints, security assumptions and acceptance criteria before implementation. Keep approved decisions traceable. |
| Architecture | Record durable choices, ownership boundaries, contracts and compatibility constraints through architecture decision records and specifications. |
| Planning and implementation | Give coding agents bounded work packages, approved repository scope, explicit verification requirements and stop conditions. Separate design, implementation and deployment authority. |
| Review | Review changes against the approved contract, not only code style. Use independent review for higher-risk changes and a bounded specification-conformance pass before declaring work complete; material gaps trigger targeted remediation rather than unlimited review loops. |
| Verification | Combine type/lint/build checks, unit tests, database integrity and authorization regressions, generated-type parity, Storybook and Playwright where appropriate. Use synthetic data and disposable database environments. |
| Acceptance and release | Verify complete user journeys, distinguish automated checks from hosted UAT, and require explicit approval for sensitive migrations and production deployment. Record blocked checks and unresolved risks rather than treating them as passed. |

## Examples in practice

**Multi-tenant platform evolution:** architecture contracts distinguish durable identity, scoped permissions and run participation. Additive migrations and compatibility tests protect working gameplay while new platform capabilities are integrated on a separate validation track.

**Financial data integration:** provider adapters, immutable evidence and canonical financial records have explicit contracts. Synthetic financial journeys and disposable database tests avoid using personal data in verification. Provider connection, implementation acceptance and production release remain separate milestones.

## Toolchain

GitHub issues and pull requests, architecture decision records, Codex and other AI coding agents, GitHub Actions, Docker-backed disposable databases, Storybook, Playwright, unit and SQL regression tests, and controlled Vercel/Supabase deployment workflows.

## Maturity

These controls are drawn from active engineering practice across the projects. Exact gates vary with risk and project maturity. Independent review, automated verification and user acceptance provide distinct evidence; the documented workflow is not a claim that every project has completed every gate.

## What this demonstrates

An AI-enabled software delivery model in which agents assist execution, architecture and quality decisions remain accountable, and the evidence required for release is explicit and reviewable.
