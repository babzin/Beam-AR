# Beam AR — Product Requirements

## 1. Product summary

Beam AR is a private-session, location-based AR game in which consenting participants use their own phones to view a camera/AR scene and interact with shared virtual game elements. The game represents player status and interactions through virtual UI and touchscreen controls.

This is a digital game, not a physical combat simulation. No real weapons, weapon mounts, physical projectiles, or real-world targeting mechanics are part of the product.

## 2. Goals

1. Prove that two phones can join the same private match.
2. Show a stable virtual representation of enrolled participants or their game status.
3. Support safe, touchscreen-based virtual tagging/objective interactions.
4. Preserve match identity and game state when a participant is temporarily out of camera view.
5. Prevent silent identity swaps when people cross or tracking becomes uncertain.
6. Support portrait and landscape layouts without restarting the match.
7. Keep the first prototype buildable and testable at zero monetary cost.

## 3. Non-goals for the first prototype

- Public matchmaking or global player discovery.
- Large-scale production hosting or a guaranteed concurrent-player target.
- Persistent real-world player-location history.
- Facial recognition, face embeddings, biometric identity, or demographic inference.
- Uploading raw camera streams for identity matching.
- Automatic identification or tracking of bystanders.
- Wearables, weapon-shaped controllers, physical projectiles, or weapon attachments.
- Shrinking physical play areas, pressure to run, or countdown mechanics that could cause unsafe movement.
- Payments, monetization, ads, or an admin analytics platform.
- 3D avatar customization or complex cosmetics.

## 4. Participants and consent

- A participant must explicitly join a private match before becoming a game participant.
- The host explains the camera and tracking behavior before the match starts.
- Camera permission is requested only when the user enters the AR play flow.
- The app must provide a clear way to pause camera use or leave the match.
- Bystanders are not enrolled, scored, assigned identities, or represented as players.
- If the environment is crowded or unsuitable, the game should advise the host not to start.

## 5. Match flow

1. Host creates a private room.
2. Other players join using a short room code or QR invitation.
3. Each participant sees the match rules and confirms participation.
4. Players select a team or receive one according to the selected game mode.
5. The app establishes a temporary participant-to-device association using a one-time visual handshake.
6. A local tracker may maintain a temporary visual track while confidence remains sufficient.
7. Touchscreen controls trigger virtual interactions governed by server-authoritative game rules.
8. When a track is lost or ambiguous, the participant remains in the match but is marked temporarily untracked or awaiting confirmation.
9. Host ends the match; temporary association and spatial data are deleted according to the retention policy.

## 6. Functional requirements

### FR-01 — Private lobby
- Host can create a private match.
- Participants can join using a room code or invitation QR.
- Room codes are random, short-lived, rate-limited, and not treated as authentication secrets by themselves.
- Host can start and end a match.

### FR-02 — Participant registry
- Each joined device receives a random, match-scoped participant ID.
- Display names are user-selected and treated as untrusted input.
- A participant's match ID is independent of screen orientation and temporary camera tracks.

### FR-03 — Visual handshake
- A participant can display a one-time, short-lived visual code.
- Another participant's device can scan it to establish the initial association.
- Codes are single-use, expire quickly, and contain no personal information.
- The handshake is only an initial association aid; it does not guarantee permanent visual identity continuity.

### FR-04 — Tracking and confidence
- Any computer vision processing occurs on-device for the prototype.
- No facial recognition or face matching.
- Tracking uses temporary, non-biometric identifiers.
- The system maintains explicit confidence states.
- If identity confidence is below the agreed threshold, the app asks for user confirmation rather than silently reassigning a track.

### FR-05 — Temporary loss and recovery
- Losing camera visibility does not remove a participant from the match.
- Health/score/team state remains in match state.
- Last-known position must never be displayed as a live position.
- On reappearance, restore the prior association only when confidence is adequate; otherwise request confirmation.

### FR-06 — Shared AR scene
- Validate shared spatial alignment on actual supported devices.
- Do not assume AR Foundation alone provides shared-world multiplayer alignment.
- If shared alignment is not reliable, use a simpler synchronized virtual board/objective mode as a fallback.

### FR-07 — Safe interaction
- Interactions are initiated through on-screen buttons or taps on virtual game objects.
- Effects are virtual and clearly distinguished from real-world activity.
- No real projectiles, weapon-shaped controllers, or real-world targeting instructions.
- The game must not reward sprinting, entering roads, climbing, trespassing, or approaching strangers.

### FR-08 — Boundaries
- Host defines and reviews the play area before starting.
- Boundary warnings are informational and non-coercive.
- Crossing a boundary can pause interactions or apply a virtual objective penalty; it must not pressure a player to run back.
- Wi-Fi signal strength is not accepted as precise location or boundary detection.

### FR-09 — Orientation
- Portrait and landscape are supported.
- Orientation changes update layout only; they do not create a new participant, restart the match, or reset game state.

### FR-10 — Match state
- Server/host-authoritative rules govern teams, virtual health/points, cooldowns, and match events.
- Clients may animate presentation locally but cannot authoritatively award themselves points or alter another player's state.

## 7. Non-functional requirements

- **Privacy:** collect the minimum data needed for a match.
- **Security:** validate all network messages and enforce server-side rules.
- **Resilience:** recover from temporary network loss without duplicating participants or match events.
- **Performance:** establish measured frame-rate, latency, memory, and battery targets after a baseline device test.
- **Accessibility:** readable contrast, scalable UI, clear status indicators, and non-color-only team identification.
- **Maintainability:** small modules, documented interfaces, automated tests, and explicit architecture decisions.
- **Cost:** no paid dependency or service in the initial development path.

## 8. Acceptance criteria for the first vertical slice

- Two Android devices can join one private session on a supported local network.
- Both devices display the same match roster and a synchronized virtual game state.
- One-time handshake can associate a consenting participant with a temporary match ID.
- Losing a visual track does not remove or reset that participant's match state.
- Ambiguous tracking results in a confirmation state, not a silent identity swap.
- Touchscreen interaction updates the authoritative virtual game state.
- Rotating either phone does not restart the match or change participant identity.
- Ending the match clears temporary tracking/association data.
- No raw camera footage is sent to the backend.
- The build and tests run without paid services.

## 9. Product risks

1. Cross-device shared AR alignment may be difficult without cloud anchors or paid infrastructure.
2. Markerless person tracking may be unreliable across occlusion, lighting changes, and crowded scenes.
3. Android device capability varies significantly.
4. Free relay/hosting quotas may not support remote multiplayer.
5. Camera use can affect battery, thermals, and frame rate.

These risks are addressed through early prototypes and explicit fallback modes, not by assuming the technology will work.
