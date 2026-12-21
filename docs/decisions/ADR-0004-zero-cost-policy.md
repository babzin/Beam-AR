# ADR-0004: Zero-cost development policy

- **Status:** Accepted
- **Date:** 2026-12-21

## Context

The owner requires the project to be built with a $0 budget using Antigravity inside Visual Studio Code.

## Decision

Use free/open-source tooling where practical. The initial prototype must work locally without paid APIs, relay services, cloud databases, or hosting. Verify current license terms, free-tier quotas, and credit-card requirements before adding any third-party service.

## Consequences

- No paid dependency may be added without explicit owner approval.
- Free-tier quotas and terms must be documented and rechecked before deployment.
- Remote multiplayer and production hosting are deferred until a viable no-cost option is verified.
- Do not confuse a free development tool with free production operations.
