# Beam AR — Test Strategy

## 1. Testing principles

- A feature is not complete because it compiles.
- Every phase defines expected behavior and evidence before implementation.
- Test on physical Android devices early; editor simulation is not sufficient for camera, AR, network, battery, or thermal behavior.
- Record device model, OS version, Unity version, build configuration, and test conditions.
- Keep tests repeatable and free of paid services.

## 2. Test layers

### EditMode/unit tests
- Match state transitions.
- Participant registry uniqueness.
- Handshake expiry, single-use, and replay rejection.
- Command validation and request deduplication.
- Boundary/rules calculations using synthetic test data.
- Orientation-independent identity/state.
- Retention and cleanup logic.

### PlayMode/integration tests
- Lobby creation/join/leave.
- Host-authoritative interaction.
- Disconnect/reconnect behavior.
- Camera permission denied/accepted flows.
- AR session start/stop/reset.
- Camera tracking lost/recovered states.
- Match-end cleanup.

### Device tests
- Two Android phones on the same local network.
- Different supported screen sizes and aspect ratios.
- Portrait-to-landscape rotation during lobby and active match.
- App background/foreground and incoming interruption.
- Camera permission changes in system settings.
- Low-light and bright-light perception checks in a controlled, consent-based test space.
- Thermal and battery observation during a bounded test session.

## 3. Player-association acceptance suite

1. Two participants complete the visual handshake.
2. Four participants complete the handshake.
3. Multiple consenting participants appear in the camera view.
4. Participants cross paths: no silent identity swap.
5. One participant is briefly occluded: match state remains unchanged.
6. Camera view is lost: participant becomes TemporarilyUntracked, not Eliminated.
7. Reappearance with high confidence restores the association.
8. Reappearance with ambiguous confidence requires confirmation.
9. Rotate the phone: participant ID and match state remain unchanged.
10. End match: local temporary track/association data is cleared.

Do not use bystanders as test subjects without informed consent. Use consenting testers and a controlled test area.

## 4. Multiplayer acceptance suite

- Invalid room code rejected.
- Expired room code rejected.
- Non-member command rejected.
- Forged score/health/team update rejected.
- Replayed request does not apply twice.
- Oversized and malformed messages rejected safely.
- Host disconnect ends or safely pauses the prototype match; no silent state corruption.
- Two clients converge on the same authoritative state after reconnect.

## 5. Performance measurements

Measure before setting hard product targets:
- Frame rate and frame-time spikes.
- AR tracking stability.
- Perception inference time.
- Association recovery time.
- Network round-trip and state convergence time.
- Memory usage.
- Battery consumption over a fixed-duration session.
- Device temperature/thermal throttling.

Report averages and worst observed values, test device, and sample size. Never claim broad compatibility from a single device.

## 6. Definition of done

A task is done only when:
- Requirements are implemented.
- Relevant automated tests pass.
- Manual test steps and results are recorded.
- No known critical/high-severity regression remains.
- Privacy/security checks are completed.
- Documentation and architecture decisions are updated.
- The Git diff contains only intended changes.
- The project opens and builds on the agreed development environment.

## 7. Antigravity implementation report

For every task, require:
- Summary of changes.
- Exact files created/modified/deleted.
- Commands run.
- Test names and pass/fail results.
- Build result and target device/editor version.
- Known limitations and untested paths.
- Dependency additions and license notes.
- Confirmation that no secrets or paid services were introduced.
