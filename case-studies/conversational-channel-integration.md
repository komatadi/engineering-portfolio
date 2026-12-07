# Case Study — Conversational Channel Integration & Agent Orchestration

## Context

A conversational assistant needed to interact with an existing application through a messaging channel. An early question-and-answer experiment evolved toward a separation of transport, AI reasoning, runtime state and domain services.

WhatsApp was the first implemented channel. The architecture explores a reusable channel-adapter pattern rather than embedding business logic directly into a messaging bot.

## Architecture

```mermaid
flowchart TD
    C["Messaging channel"] -->|"Inbound webhook"| T["Transport adapter"]
    T --> V["Webhook validation and identifier normalization"]
    V --> A["Agent orchestration"]
    A --> L["OpenAI intent and response planning"]
    A --> S["Agent runtime state"]
    A --> D["Private domain APIs"]
    D --> I["Domain identity resolution and operations"]
    I --> B["Domain data"]
    A -->|"Response, when appropriate"| T
    T -->|"Outbound message"| C
```

*Illustrative integration pattern; additional channels are an extension opportunity.*

## Key engineering decisions

### 1. Keep channel transport independent

The adapter receives webhook events, validates configured secrets and group allowlists, extracts channel identifiers and normalizes messages for an internal agent service. It sends a channel response only when the agent returns one.

Messaging transport does not own domain rules.

### 2. Separate agent reasoning from domain operations

The agent service uses OpenAI for intent extraction and response planning, persists its own runtime state in Supabase, and invokes private domain APIs for application operations.

Domain ownership remains with the application, not the messaging adapter or model.

### 3. Resolve external identities explicitly

Channel-specific sender identifiers are not automatically trusted business identities. The domain service resolves normalized observations to its own person model. Unknown or ambiguous identities remain pending for administrative resolution instead of being guessed.

### 4. Define service trust and runtime boundaries

Webhook secrets, channel allowlists and service-to-service credentials establish explicit boundaries between the adapter, agent and domain application. A Docker Compose-based NAS deployment configuration supports long-running messaging services with separate PostgreSQL and Redis infrastructure; the domain application and agent state use managed Supabase.

## Technologies

Node.js, TypeScript, OpenAI, REST APIs, webhooks, Evolution API, Docker Compose, Redis, PostgreSQL, Supabase and NAS/container hosting.

## Implementation maturity and enterprise evolution

The repository contains a messaging adapter, agent service and private domain integration for the initial channel, with unit tests for payload parsing and normalization. Additional channel adapters, durable queueing, retry/idempotency guarantees, centralized identity, policy enforcement, tracing and human escalation are proposed extensions, not claimed deployed capabilities.

## What I owned

The evolution from conversational prototype to channel/domain separation, agent responsibilities, identity resolution model, service trust boundaries, runtime state and long-running deployment architecture.

## What this case study demonstrates

How a conversational channel can expose existing application capabilities while keeping transport, AI reasoning and domain ownership independently evolvable and governable.
