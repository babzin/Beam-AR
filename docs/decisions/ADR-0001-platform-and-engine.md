# ADR-0001: Mobile platform and game engine

- **Status:** Proposed — validate in Phase 1
- **Date:** 2026-12-21

## Context

Beam AR requires a phone camera, AR capabilities, touch UI, orientation changes, and a path to Android first with possible iOS support later. Development budget is $0.

## Decision

Prototype with Unity + C#. Evaluate AR Foundation with the relevant Android provider. Android is the first target. Do not build the production feature set before confirming a clean device build and license eligibility.

## Alternatives considered

- **Native Android:** strong platform integration, but separate iOS implementation later.
- **Godot:** open-source and attractive for a zero-cost project, but AR ecosystem/support must be validated for this specific cross-platform use case.
- **Unity:** mature mobile game workflow and AR Foundation ecosystem; license terms and current free-tier eligibility must be checked.

## Consequences

- Unity project and package versions must be pinned.
- AR Foundation does not provide shared-world multiplayer alignment by itself.
- Do not assume every Android device supports the required AR capability.
- Revisit this decision if current Unity terms or project requirements make the $0 path unsuitable.
