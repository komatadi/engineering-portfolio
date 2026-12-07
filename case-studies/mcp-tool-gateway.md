# Case Study — MCP Tool Gateway for Enterprise APIs

## Context

Existing application capabilities often already have explicit API contracts. Agentic systems should be able to consume those capabilities without requiring their underlying domain logic to be rewritten.

This case study presents a generalized API-to-agent interoperability pattern explored through a small MCP implementation. No company-specific APIs, schemas or implementation artifacts are reproduced.

## Architecture

```mermaid
flowchart LR
    O["OpenAPI contract"] --> T["Agent-facing tool definitions"]
    T --> G["MCP tool gateway"]
    A["MCP-compatible AI client"] -->|"Discovery and invocation"| G
    G -->|"Authenticated API request"| B["Existing business API"]
    B --> D["Domain services and data"]
```

## Key engineering decisions

### 1. Reuse existing business capabilities

The gateway adapts existing API operations into agent-facing tools. Business rules and data ownership remain with the domain service rather than being duplicated in the agent or gateway.

### 2. Derive tools from an explicit contract

OpenAPI provides machine-readable operation and parameter definitions. A tool-generation workflow can use that contract to reduce duplicated integration definitions and make the interface easier to evolve.

### 3. Make the upstream trust boundary explicit

The gateway holds the upstream API credential server-side and authenticates calls to the existing API. This creates a natural integration point for future policy enforcement.

Upstream bearer authentication is not equivalent to a fully governed agent authorization model. Per-user and per-agent permissions require separate design and verification.

### 4. Use standard tool interoperability and operational checks

The reference implementation uses MCP over Streamable HTTP and a Node.js/TypeScript serverless deployment configuration. Local tooling, upstream smoke checks and remote tool-discovery checks are part of the engineering workflow.

## Technologies

Model Context Protocol (MCP), OpenAPI, Node.js, TypeScript, Streamable HTTP, REST, upstream bearer authentication, Vercel deployment configuration and smoke verification scripts.

## Implementation maturity and enterprise evolution

The work is a focused interoperability prototype, not a production enterprise tool registry. An enterprise extension would require tool/version lifecycle management, workload identity, per-agent and per-user authorization, policy and audit, rate limits, observability and approval for consequential operations.

## What I explored

API-to-tool contract mapping, protocol and transport choice, upstream authentication boundaries, deployment and tool-discovery verification, and the implications of reusing existing business capabilities from AI clients.

## What this case study demonstrates

How standardized agent tools can make existing APIs consumable by AI systems while preserving domain ownership and creating a clear boundary for enterprise governance.
