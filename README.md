# Beam AR

**A privacy-first, consent-based multiplayer augmented-reality game.**

Beam AR is a mobile game concept where people join a private match and interact with shared virtual objectives and game elements through their phones. The experience is designed around safe, touchscreen-based virtual gameplay.

> **Safety by design:** Beam AR is entirely digital. It does not use real weapons, weapon attachments, physical projectiles, or real-world targeting. Bystanders are never enrolled or tracked as players.

## Project status

| Item | Current status |
|---|---|
| Project stage | Architecture and repository foundation complete |
| Current phase | Phase 1 — environment and mobile app shell |
| Budget | $0 target; free and open-source tooling only |
| Development environment | Antigravity in Visual Studio Code |
| Initial platform | Android |
| Game engine | Unity + C# (proposed; compatibility and license checks required) |
| Application code | Not yet implemented |
| Backend and database | Not required for the first local prototype |

The architecture and product requirements are documented. The Unity application itself has not yet been generated. Phase 1 is not complete until the project builds and launches on a physical Android device.

## Product goals

- Let consenting players create and join private matches.
- Give each enrolled participant a temporary match identity.
- Support shared virtual objectives and safe on-screen interactions.
- Preserve match identity when a player is briefly out of view.
- Ask for confirmation when visual tracking is uncertain; never silently swap identities.
- Support portrait and landscape layouts.
- Prove the core experience on a small number of real devices before expanding scope.

## Safety and privacy commitments

- Participation is opt-in and limited to people who have joined the match.
- The host must choose a suitable play area. The game must not encourage running, trespassing, entering roads, climbing, or approaching strangers.
- Bystanders are not identified, enrolled, scored, or tracked as players.
- No facial recognition, face embeddings, or biometric identity matching.
- Raw camera footage stays on the device and is not uploaded for player identification.
- Camera access is requested only when needed and can be paused by the user.
- Temporary tracking and spatial references are minimized and cleared when the match ends.
- A lost camera track is not the same as elimination from a match.
- Last-known positions must never be presented as live positions.

Read [Privacy and Security](docs/PRIVACY_SECURITY.md) for the full requirements.

## Proposed technical direction

These are candidates and architectural decisions to validate, not claims about implemented functionality.

| Area | Initial direction |
|---|---|
| Mobile application | Unity and C# |
| AR | Unity AR Foundation with a compatible Android provider |
| Android support | Verify target-device support before committing to a device baseline |
| Multiplayer | Small host-authoritative local-network prototype |
| Computer vision | Evaluate on-device detection/tracking; no face recognition |
| Match state | In-memory for the first prototype |
| Backend | None required for the first local prototype |
| Persistence | Deferred until a demonstrated need |
| Automated tests | Unity Test Framework plus real-device acceptance tests |

Unity AR Foundation does not, by itself, solve shared spatial alignment between multiple phones. That is a separate experiment with a synchronized virtual-board fallback if reliable alignment cannot be demonstrated.

## Development roadmap

Work is divided into gated phases. Each phase must meet its exit criteria and pass review before the next phase begins.

1. **Phase 0 — Architecture and repository foundation:** product requirements, architecture, data model, privacy/security, test strategy, roadmap, and repository conventions.
2. **Phase 1 — Environment and mobile shell:** verify the free toolchain, generate the Unity Android project, create a minimal boot scene, and build/run on a physical device.
3. **Phase 2 — Basic UI and local match state.**
4. **Phase 3 — Two-device local multiplayer.**
5. **Phase 4 — Camera and AR capability test.**
6. **Phase 5 — Shared spatial reference experiment.**
7. **Phase 6 — Participant registration and association prototype.**
8. **Phase 7 — Virtual game rules and safe touchscreen interactions.**
9. **Phase 8 — Safe play-area boundaries and accessibility.**
10. **Phase 9 — Hardening and closed testing.**

See the detailed [Development Roadmap](docs/ROADMAP.md).

## Repository guide

- `docs/` — product, architecture, data, privacy, testing, roadmap, and decision records.
- `apps/mobile/` — planned Unity mobile application; created during Phase 1.
- `packages/` — shared code or contracts, only when genuinely needed.
- `services/` — optional future services; not required for the first local prototype.
- `tools/` — development and validation scripts.
- `infra/` — future infrastructure configuration, only if a suitable option is verified and approved.

See [Repository Structure](docs/REPOSITORY_STRUCTURE.md) for the intended layout.

## Working on the project

1. Read this README and the relevant documents in `docs/`.
2. Work only on the currently approved phase and its acceptance criteria.
3. Keep changes small, focused, and reviewable.
4. Do not add paid services, paid APIs, subscriptions, or dependencies requiring a paid upgrade without explicit approval.
5. Do not commit credentials, private keys, tokens, or personal data.
6. Add or update tests for changed behavior and run the available checks.
7. Review the complete diff before committing.
8. Report exactly what changed, which commands were run, test/build results, device details, and known limitations.

The detailed instructions for the coding agent are in [Antigravity Workflow](docs/ANTIGRAVITY_WORKFLOW.md).

## Zero-budget policy

The project targets a $0 development budget. Prefer local development and free/open-source tools. Before adopting any editor, package, hosting provider, or third-party service, verify its current license, eligibility, usage limits, privacy terms, and whether a payment method or paid upgrade is required. A free tier is not a promise of unlimited or production-scale service.

Do not introduce cloud hosting, a central database, paid relays, analytics, accounts, monetization, or an admin dashboard into the first prototype without a clear requirement and owner approval.

## Known technical risks

- Reliable participant association through crossings and occlusion is not guaranteed; uncertainty must lead to manual confirmation.
- Shared AR alignment across devices may be unreliable and must be tested independently.
- Android AR capabilities vary by device and must be checked against the selected test hardware.
- Local-network multiplayer must be proven without silently depending on a paid relay.
- A successful prototype does not establish production readiness, security certification, or support for large player counts.

## Project documentation

- [Product Requirements](docs/PRODUCT_REQUIREMENTS.md)
- [System Architecture](docs/ARCHITECTURE.md)
- [Data Model](docs/DATA_MODEL.md)
- [Privacy and Security](docs/PRIVACY_SECURITY.md)
- [Test Strategy](docs/TEST_STRATEGY.md)
- [Development Roadmap](docs/ROADMAP.md)
- [Repository Structure](docs/REPOSITORY_STRUCTURE.md)
- [Antigravity Workflow](docs/ANTIGRAVITY_WORKFLOW.md)
- [Architecture Decision Records](docs/decisions/)
