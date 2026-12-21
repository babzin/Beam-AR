# Beam AR — Data Model

The first prototype keeps match data in memory on the host. This document defines logical contracts, not a mandate to add a database now.

## Identifiers

All identifiers are random and scoped appropriately:
- `roomId`: random room identifier; not a secret.
- `participantId`: random ID unique within a match; not a device hardware ID.
- `handshakeToken`: cryptographically random, short-lived, single-use secret.
- `requestId`: random command ID used for deduplication.
- `localTrackId`: temporary device-local tracking handle; never treated as global identity.

Do not derive identifiers from names, phone numbers, advertising IDs, MAC addresses, or camera features.

## Core entities

### Match
- `id`
- `hostParticipantId`
- `status`: Lobby | Starting | Active | Paused | Ended
- `createdAt`
- `expiresAt`
- `rulesetVersion`
- `participants[]`

### Participant
- `id`
- `displayName` (user-selected, length-limited, sanitized for display)
- `teamId`
- `connectionState`
- `gameState`
- `joinedAt`

### ParticipantGameState
- `virtualPoints`
- `virtualHealth` (only if selected game mode uses it)
- `status`: Active | TemporarilyUntracked | ConfirmationRequired | Eliminated | Disconnected
- `cooldownEndsAt` (if applicable)

Game state is controlled by the host authority. A client cannot submit authoritative values for these fields.

### Handshake
- `tokenHash`
- `participantId`
- `issuedAt`
- `expiresAt`
- `consumedAt`
- `consumedByParticipantId`

Store only a hash of a handshake token where practical. A token is single-use, short-lived, and invalidated after consumption or match end.

### LocalAssociation (device-local, ephemeral)
- `localTrackId`
- `participantId`
- `confidenceBand`: High | Medium | Low
- `lastConfirmedAt`
- `state`: Tracking | TemporarilyUntracked | ConfirmationRequired
- `expiresAt`

Do not synchronize raw camera frames, face data, or unnecessary visual descriptors.

## State and event contracts

Events are immutable facts emitted by the host:
- `ParticipantJoined`
- `ParticipantReadyChanged`
- `ParticipantAssociationConfirmed`
- `ParticipantTrackingLost`
- `ParticipantTrackingRestored`
- `AssociationConfirmationRequired`
- `VirtualInteractionAccepted`
- `ScoreChanged`
- `MatchStarted`
- `MatchEnded`

Every client command includes:
- protocol version
- room ID
- sender participant ID
- request ID
- command type
- bounded payload
- client timestamp for diagnostics only (not trusted for authority)

## Validation

- Reject unknown protocol versions and command types.
- Validate room membership and sender identity.
- Enforce payload size limits and rate limits.
- Validate all numbers for finite values and permitted ranges.
- Sanitize display names and text.
- Deduplicate request IDs within a bounded retention window.
- Never trust client-provided score, health, team, target identity, or match status.

## Retention

- Handshake tokens expire quickly and are invalidated after use.
- Local track IDs and association state expire when no longer needed and are cleared at match end.
- Match state is held in memory in the first prototype and disappears when the session ends.
- Do not add persistent match histories without a documented product need and explicit user-facing disclosure.
