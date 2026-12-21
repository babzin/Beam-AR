# ADR-0002: Multiplayer topology for the first prototype

- **Status:** Proposed — validate in Phase 3
- **Date:** 2026-12-21

## Context

The project must be developed and tested with $0. Remote relay and always-on hosting may require payment or impose free-tier limits.

## Decision

Start with a host-authoritative local-network prototype. Evaluate Unity Netcode for GameObjects and a direct local transport on real Android devices. The host validates all game commands and owns authoritative match state.

Do not make a paid relay, cloud database, or continuously running server a prerequisite for the first playable slice.

## Consequences

- The first multiplayer milestone is local-network only.
- Host loss may end the prototype match; host migration is deferred.
- Internet multiplayer requires a separate architecture and verified cost/quotas.
- A successful LAN test does not prove remote internet connectivity or production scale.
