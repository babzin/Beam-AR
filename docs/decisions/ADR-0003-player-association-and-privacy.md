# ADR-0003: Participant association and privacy

- **Status:** Accepted
- **Date:** 2026-12-21

## Context

A joined phone/device cannot by itself tell the game which visible person corresponds to that participant. The game needs an explicit initial association while avoiding biometric identification and bystander tracking.

## Decision

Use a consent-based, temporary visual handshake to establish the initial association. The participant displays a one-time token; another participant scans it; the token is validated, consumed, and expires. On-device tracking may maintain a temporary local track. If confidence becomes ambiguous, require manual confirmation.

No facial recognition, face embeddings, raw camera upload for identification, or automatic bystander enrollment.

## Consequences

- The handshake is not a guarantee of continuous identity tracking.
- Crossing/occlusion tests are mandatory.
- Match identity remains independent of local track IDs and AR anchors.
- Match state survives temporary camera loss.
- Temporary association data is cleared when no longer needed and at match end.
