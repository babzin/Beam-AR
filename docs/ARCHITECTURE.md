# Beam AR — System Architecture

## 1. Architecture principles

- Prove technical risk early; do not build speculative infrastructure.
- Keep the first playable prototype local-network and host-authoritative.
- Separate match identity from camera tracks and AR anchors.
- Keep raw camera frames on the device.
- Treat visual association as probabilistic, never as guaranteed identity.
- Keep game rules authoritative and validate every client command.
- Use interfaces around networking, tracking, and spatial alignment so prototypes can be replaced.
- Keep all initial dependencies free/open-source and verify current license terms before adoption.

## 2. Proposed technology baseline

| Layer | Candidate | Decision status |
|---|---|---|
| Game client | Unity + C# | Provisional |
| AR abstraction | Unity AR Foundation | Provisional |
| Android AR provider | ARCore XR Plugin | Verify device support and current Unity compatibility |
| iOS AR provider | ARKit XR Plugin | Later; not part of first milestone |
| UI/input | Unity UI + Input System | Provisional |
| Computer vision | Evaluate on-device person detection/tracking options | Research spike; no library selected |
| Multiplayer | Unity Netcode for GameObjects (NGO) | Prototype candidate |
| Local transport | NGO transport supported by selected topology | Validate on devices |
| Backend | None required for first local prototype | Deliberate |
| Persistence | In-memory match state initially | Deliberate |
| Later persistence | SQLite for local data; PostgreSQL only if a backend needs it | Deferred |
| Admin UI | None in MVP | Deferred |
| CI | GitHub Actions free allowance, if available and sufficient | Optional; verify quotas |

### Zero-cost policy

A free editor license or service tier is not automatically suitable forever. Before adoption, check current eligibility, usage caps, attribution requirements, commercial terms, data processing terms, and exit options. Do not add a service that requires a credit card or paid upgrade for the intended test without owner approval.

## 3. Runtime topology — first prototype

The first prototype should use one phone as the host/authority for a small private session, with another phone joining over a supported local network. The host validates game commands and distributes match state.

This is a prototype topology, not a production scaling claim. If the selected Unity networking stack cannot reliably support the chosen host/client transport without a relay, test a direct local-network transport or revise the prototype. Do not silently depend on a paid relay.

## 4. Logical components

### Mobile client
- **App bootstrap:** configuration, scene loading, lifecycle.
- **Consent and permissions:** explain camera use; request camera permission in context.
- **Lobby UI:** room creation/join, roster, team selection, ready state.
- **Camera/AR adapter:** AR session lifecycle, camera access, device capability checks.
- **Local perception adapter:** interface to on-device person detection/tracking experiment.
- **Association manager:** maps a temporary local track to a match participant only after handshake/confirmation.
- **Confidence manager:** determines confirmed, uncertain, lost, and confirmation-required states.
- **Spatial reference adapter:** manages local AR origin and any shared reference experiment.
- **Game input:** touchscreen virtual interactions.
- **Presentation:** virtual HUD, score/status, objective UI, orientation-aware layouts.
- **Network client:** authenticated session messages and reconnect handling.
- **Privacy controller:** clears temporary state and handles camera pause/exit.

### Host / match authority
- **Room manager:** room lifecycle, join validation, capacity, expiry.
- **Participant registry:** random match-scoped IDs and roster.
- **Handshake validator:** one-time token issuance, expiry, single-use validation.
- **Match state:** teams, virtual health/points, cooldowns, objectives, match status.
- **Command validator:** checks sender, membership, command type, rate, and game rules.
- **Event broadcaster:** publishes authoritative state changes.
- **Session cleanup:** invalidates room tokens and clears transient state.

### Optional future service
Only introduce a remote backend when remote play is a proven requirement and a free, suitable hosting option has been verified. Separate identity/account services from transient match state. Never make raw camera streams a backend dependency.

## 5. Identity and tracking model

A phone joining a room proves that a device joined; it does not prove which visible person corresponds to that device.

Use this staged model:

1. A participant joins and receives a random match-scoped ID.
2. The participant displays a one-time visual handshake token.
3. Another participant scans it; the host validates and consumes the token.
4. The local perception system creates a temporary track.
5. Association manager links that track to the match ID for that local device.
6. Confidence manager monitors continuity.
7. If the track is lost, mark it temporarily untracked.
8. If a candidate reappears but identity is ambiguous, require manual confirmation.

A QR/visual handshake only bootstraps association. It does not solve all later re-identification problems. Do not use face recognition, face embeddings, or biometric identity matching.

## 6. State machine

`Registered → AwaitingHandshake → Confirmed → Tracking`

From `Tracking`:
- temporary occlusion/loss → `TemporarilyUntracked`
- uncertain candidate → `ConfirmationRequired`
- confirmed recovery → `Tracking`
- user leaves or match ends → `Disconnected` / `Expired`

`Eliminated` is a separate game-rule state and must not be inferred from camera loss.

## 7. Shared spatial alignment

AR Foundation provides device AR capabilities; it does not by itself guarantee that two phones share the same coordinate frame.

Build a dedicated experiment:
- Establish a local AR origin on each device.
- Test a shared reference approach on the exact target devices.
- Measure alignment error and drift.
- Test reset/relocalization behavior.
- Keep participant identity separate from AR anchor identity.
- If alignment is unreliable, use a synchronized 2D/virtual objective mode as the fallback for multiplayer testing.

Do not represent approximate coordinates as precise or live player locations.

## 8. Network authority and message flow

Clients send intent, not authoritative outcomes. Example flow:

1. Client sends a typed interaction request with match ID, participant ID, request ID, and input payload.
2. Host verifies that the participant is connected and active.
3. Host validates the action against range-independent game rules, cooldowns, team rules, and current match state.
4. Host applies the state transition once.
5. Host broadcasts the authoritative event/state snapshot.
6. Clients render the result.

Every command must be validated. Deduplicate request IDs and reject stale, malformed, oversized, or unauthorized messages. Never trust a client-supplied score, health value, team, or claimed hit result.

## 9. Data boundaries

### Persistent (only if later required)
- Account identifier or local profile identifier.
- User-selected display name.
- Minimal security and consent preferences.
- Match summary only if users explicitly opt in and the feature is justified.

### Match-scoped transient
- Room ID and expiry.
- Random participant IDs.
- Team and game state.
- One-time handshake token hashes/expiry/consumed status.
- Temporary local track IDs and confidence.
- Temporary spatial references required for the session.

### Never collect for MVP
- Raw camera recordings or streams.
- Face templates/embeddings.
- Bystander identities.
- Permanent real-world movement trails.
- Background location.
- Contact lists or unrelated device identifiers.

## 10. Failure handling

- Network disconnect: retain local display state briefly, mark connection status, then reconcile from host snapshot.
- Host disconnect: first prototype may end the match safely; host migration is deferred.
- Camera permission denied: offer non-camera lobby/exit path; do not bypass permission.
- Camera tracking lost: preserve game state and show temporarily untracked.
- Identity ambiguity: pause identity-dependent interactions and ask for confirmation.
- AR session reset: rebuild local spatial session without changing match participant ID.
- Orientation change: rebuild layout only.
- Match end: invalidate room and handshake tokens; clear temporary tracking state.

## 11. Deployment evolution

- **Prototype:** two or more devices on the same local network; one host phone.
- **Closed test:** evaluate a self-hosted or free-tier dedicated server only after validating actual quotas and operational requirements.
- **Production:** requires a reviewed hosting, abuse prevention, monitoring, backup, privacy, and incident-response plan. Production availability and scale cannot be guaranteed at $0.
