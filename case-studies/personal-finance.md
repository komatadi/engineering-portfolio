# Case Study — Financial Data Integration & Intelligence Platform

## Context

A personal finance platform needs to consolidate information from different financial providers without losing source evidence or treating uncertain interpretations as financial facts.

The project evolved from native iOS experimentation into a responsive Next.js PWA backed by a Python financial worker and Supabase. It combines document ingestion with read-only provider integrations, using deterministic data processing as the foundation for future financial intelligence.

## Architecture

```mermaid
flowchart TD
    D["PDF and CSV statements"] --> W["Provider-neutral Python ingestion"]
    B["Banking API / FinTS"] --> W
    I["Read-only investment integrations"] --> W
    W --> E["Source evidence and import history"]
    W --> C["Validation and reconciliation"]
    E --> C
    C --> K["Canonical financial records"]
    K --> R["Cash, portfolio and net worth read models"]
    R --> P["Responsive Next.js PWA"]
    P -->|"Owner-authorized import and review"| W
```

*Conceptual data flow. Provider adapters and operational acceptance have different maturity levels.*

## Key engineering decisions

### 1. Separate provider integration from financial truth

Provider-specific adapters handle document families, account binding, API connection and normalization. A shared ingestion layer preserves source lineage and validates evidence before promoting canonical financial records.

Documents and provider API reads are independent evidence paths. Connecting a provider does not automatically start an import or authorize a schedule.

### 2. Preserve evidence and reconcile across sources

```text
Source document or provider observation
    → Import run and source records
    → Duplicate / conflict / reconciliation
    → Canonical financial event
    → Derived financial views
```

Source hashes, source-specific identities and cross-source reconciliation prevent repeat imports from silently duplicating or overwriting accepted records. Independently obtained statement and API evidence may support the same canonical transaction; both sources remain traceable. Ambiguous matches and conflicting balance observations require review.

### 3. Keep financial calculations deterministic

Exact decimal arithmetic, explicit currencies, dated balance observations and deterministic rules remain authoritative for amounts and financial reconciliation. LLM-based interpretation or classification is a possible downstream capability, not a source of monetary truth.

### 4. Design for privacy and controlled deployment

The architecture uses authenticated access, household-scoped authorization, private source storage and server-side financial services. Synthetic fixtures, disposable databases and negative authorization tests are used to verify isolation.

The active development and integration environment uses Vercel and Supabase Cloud. A self-hosted NAS deployment of the PWA, worker and dedicated database/storage services is the production target, subject to separate release and operational acceptance.

## Technologies

Next.js PWA, React, TypeScript, Python, Supabase/PostgreSQL/Auth/Storage, RLS, PDF/CSV parsing, Decimal arithmetic, FinTS, provider APIs, Docker/NAS, Vercel, pytest, pgTAP, Playwright and GitHub Actions. SwiftUI remains an earlier exploration and possible future client.

## Implementation maturity

- PDF/CSV ingestion, provider-neutral orchestration, financial read models and cross-source reconciliation are implemented in the integration track.
- Owner-triggered FinTS bank imports and initial read-only investment-provider connections have been integrated or accepted at implementation/sandbox level.
- Full privacy verification, remaining end-to-end acceptance, scheduled ingestion and self-hosted production rollout are not represented as complete.

## What I owned

Source-of-truth semantics, provider integration contracts, canonical data and read-model design, duplicate/conflict handling, deterministic-vs-AI boundaries, privacy requirements, deployment strategy and verification approach.

## What this case study demonstrates

How to integrate heterogeneous financial sources into a traceable, deterministic data foundation, preserving evidence and correctness before introducing intelligent interpretation or automation.
