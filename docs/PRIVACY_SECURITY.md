# Beam AR — Privacy and Security Requirements

## 1. Privacy commitments

- No facial recognition, face embeddings, biometric identification, or demographic inference.
- No raw camera video or image upload for participant identification.
- Camera frames remain on-device in the prototype.
- Only enrolled, consenting participants are game participants.
- Bystanders are not enrolled, identified, tracked as players, or added to match state.
- No background location collection or permanent real-world movement history.
- Temporary match identifiers and local tracks are deleted when no longer needed.
- Camera use is visible, permission-based, and user-controllable.

## 2. Threat model

Protect against:
- Unauthorized room joining and room-code guessing.
- Participant impersonation and handshake replay.
- Forged game commands and score manipulation.
- Duplicate/replayed requests.
- Malformed or oversized network messages.
- Accidental disclosure of tokens or personal data in logs.
- Cross-match identifier correlation.
- Insecure dependencies and exposed development credentials.
- Unintended tracking of nonparticipants.

Out of scope for the first prototype:
- Guaranteed security against a rooted/compromised participant device.
- Production-grade global anti-cheat.
- Large-scale DDoS protection.
These limitations must be documented before any public release.

## 3. Required controls

### Identity and session
- Use random match-scoped participant IDs.
- Room codes are high-entropy enough for the expected room lifetime, expire, and are rate-limited.
- Do not treat an invitation code as proof of a user's identity.
- Handshake tokens are random, single-use, short-lived, and replay-protected.
- Invalidate all room and handshake credentials when a match ends.

### Networking
- Validate every incoming message at the authority.
- Enforce room membership and allowed state transitions.
- Bound message size, frequency, and collection sizes.
- Use request IDs for deduplication.
- Do not trust client clocks or client-calculated outcomes.
- Use encrypted transport whenever traffic leaves a trusted local test network; do not ship an unencrypted public service.

### Camera and perception
- Request camera access only when needed and explain why.
- Process frames locally.
- Do not persist camera frames, face crops, face embeddings, or bystander data.
- Avoid logging image data, frame buffers, or identifying visual descriptors.
- If participant association is uncertain, pause identity-dependent actions and ask for confirmation.

### Storage and secrets
- Never commit API keys, signing keys, passwords, certificates, or private tokens.
- Keep local secrets out of source control.
- Use environment-specific configuration and documented sample files with placeholders.
- Do not store secrets in PlayerPrefs or plain-text project assets.
- Use platform-provided secure storage if a later feature requires persistent credentials.

### UI and user control
- Clearly indicate camera-active state.
- Provide pause/leave controls.
- Explain that the app may lose track of a participant and that game identity/state remains separate.
- Do not present stale last-known coordinates as current location.
- Do not pressure players to move quickly or enter unsafe spaces.

## 4. Logging policy

Allowed:
- App version, protocol version, non-identifying error codes, performance timings, and aggregate test metrics.
- Random test-session IDs that expire.

Prohibited:
- Raw frames or camera recordings.
- Face data or biometric templates.
- Exact player movement trails.
- Room or handshake secrets.
- Personal data in diagnostic logs.

## 5. Dependency and supply-chain policy

- Prefer official package registries and maintained upstream projects.
- Verify license, supported Unity version, Android requirements, maintenance activity, and transitive dependencies before adoption.
- Pin versions for reproducible builds.
- Avoid downloading arbitrary binaries or executing scripts from untrusted sources.
- Review dependency updates before merging.
- Keep Unity, Android SDK, Gradle, and plugin versions compatible.

## 6. Release gates

No external beta until:
- Camera permission and privacy flows are reviewed.
- No raw camera data is transmitted or persisted.
- Network commands are validated by authority.
- Room and handshake replay tests pass.
- Temporary data cleanup is verified.
- Logs contain no secrets or sensitive camera data.
- Known limitations and supported-device list are documented.
