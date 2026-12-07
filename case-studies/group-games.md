# Case Study — Multi-Tenant Platform Architecture

## Context

Group Games began as a mobile-first application for a single in-person social game. As new games and private communities became requirements, the challenge shifted from delivering individual features to evolving a reusable platform without destabilising existing gameplay.

Three distinct game implementations — Organ-ized Chaos, Quiz Night and Dumb Charades — provide concrete consumers with different interaction, team, timing and scoring requirements. The multi-group initiative extends the platform toward independently governed communities.

## Architecture

```mermaid
flowchart TD
    P["Platform governance"]
    P --> GA["Group A: membership and entitlements"]
    P --> GB["Group B: membership and entitlements"]
    GA --> R["Composable shared runtime"]
    GB --> R
    R --> G1["Organ-ized Chaos"]
    R --> G2["Quiz Night"]
    R --> G3["Dumb Charades"]
    P --- I["Canonical identity and authorization"]
    P --- L["Durable points and history"]
    R --- M["Runs, participants, teams, voting and timers"]
```

*Conceptual view of the existing multi-game architecture and the multi-group extension under validation. The diagram does not imply that the full multi-tenant journey is deployed to production.*

## Key engineering decisions

### 1. Compose proven capabilities, not a universal game engine

Platform owns durable person identity, group membership, access, catalog, points and history. Shared Runtime owns reusable run-scoped mechanics. Each game retains its own rules, content, progression, result semantics and award policy.

A capability is promoted to the shared runtime when real consumers demonstrate compatible needs. This preserves existing behavior and avoids premature abstraction.

> Runtime owns mechanics; games own semantics and policy.

### 2. Separate identity, authentication and authorization

A durable person is distinct from an authentication account, browser session, group membership and run participation.

The authentication work extends the platform with email OTP, password and a custom OAuth authorization-code/PKCE-based username/PIN approach for eligible players. Privileged and player access follow distinct policies. Selecting a player for a game is not proof of account ownership.

### 3. Scope access to the relevant capability

The multi-group model separates Platform Operator, Group Administrator, Game Host and Player capabilities. Membership, assignments and grants are explicit and scoped; authentication alone confers no privileged access.

Trusted server checks and PostgreSQL RLS/RPC policies are authoritative. Invitation, approval and revocation journeys are designed around these boundaries rather than relying on UI visibility.

### 4. Evolve a live platform incrementally

The migration and release strategy preserves legacy behavior while introducing new capabilities in bounded work packages. Separate development, test and production environments, guarded migration replay, generated database types and regression tests allow changes to be reviewed without treating a hosted database as a scratch environment.

### 5. Verify real user journeys

Storybook supports component and state review; Playwright exercises user journeys. Database integrity and authorization regressions complement application tests. Architecture decisions, capability inventories and acceptance criteria make the scope of each change reviewable.

## Technologies

Next.js, React, TypeScript, Supabase Auth/PostgreSQL/Storage, RLS, RPCs, OAuth/PKCE, Vercel, Storybook, Playwright, GitHub Actions and disposable local database environments.

## Implementation maturity

- Multiple game implementations and reusable runtime capabilities exist in the repository.
- Multi-group admission, role governance and authentication foundations have been developed and integrated into a dedicated validation track; authentication foundation integration was completed in December 2026.
- Existing-player account enrollment, remaining cross-group gameplay journeys and production rollout are continuing work, not completed production capabilities.

## What I owned

Platform decomposition, architecture decisions, identity and authorization contracts, shared-runtime boundaries, compatibility strategy, migration and quality gates, AI-assisted implementation reviews and user-journey acceptance.

## What this case study demonstrates

How to evolve a working application into a multi-tenant platform through explicit ownership boundaries, incremental delivery and evidence-led engineering governance — without sacrificing existing user journeys.
