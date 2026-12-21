# Beam AR — Development Roadmap

The roadmap is gated. Do not begin a later phase until the previous phase has review evidence and owner approval.

## Phase 0 — Architecture and repository foundation
**Status: Documentation created**

- Product requirements and safety scope.
- Architecture and provisional technology choices.
- Repository structure.
- Logical data model.
- Privacy/security requirements.
- Test strategy and phase gates.
- Architecture decision records.

Exit: architecture risks and unresolved choices are understood.

## Phase 1 — Environment and empty mobile shell
- Verify free Unity Personal eligibility and current terms.
- Install compatible Unity Editor, Android Build Support, SDK/NDK, and JDK using official sources.
- Create Unity project under `apps/mobile/`.
- Configure Android build target.
- Add only required packages.
- Add a minimal boot scene and app lifecycle.
- Add a reproducible setup guide.
- Build and run a blank app on one physical Android device.

Exit: clean build and launch on the selected device; no unnecessary packages.

## Phase 2 — Basic game UI and local match state
- Create orientation-aware menu, room lobby, roster, and match HUD.
- Implement match state as a pure C# domain layer.
- Add local simulated match flow before networking.
- Add EditMode tests for state transitions.

Exit: UI works in portrait/landscape and state tests pass.

## Phase 3 — Two-device local multiplayer spike
- Prototype host/client connection using a free, supported local transport.
- Evaluate Unity Netcode for GameObjects against actual Android devices.
- Synchronize room roster and a harmless virtual objective/state counter.
- Validate commands at the host.
- Test disconnect/reconnect and duplicate messages.

Exit: two devices share authoritative state without relying on paid relay/hosting.

## Phase 4 — Camera and AR capability spike
- Add AR Foundation and only the required platform provider.
- Request camera permission in context.
- Test AR session lifecycle and reset behavior.
- Measure supported-device coverage and frame rate.
- Do not yet combine this with complex player tracking.

Exit: stable camera/AR session on the target test device(s).

## Phase 5 — Shared spatial reference experiment
- Test a candidate shared-world alignment method on two devices.
- Measure alignment error and drift in a controlled area.
- Test session reset and relocalization.
- Document device and environmental limitations.
- Build a synchronized virtual-board fallback if shared alignment is unreliable.

Exit: evidence-backed choice of shared scene approach.

## Phase 6 — Participant registration and association prototype
- Implement participant registry and one-time handshake.
- Evaluate local person detection/tracking options.
- Keep processing on-device.
- Implement confidence states and manual confirmation.
- Test crossing, occlusion, loss, recovery, and orientation changes.

Exit: acceptance suite passes without silent identity swaps; limitations documented.

## Phase 7 — Virtual game rules and safe interactions
- Implement touchscreen-only virtual interaction.
- Host validates commands and applies score/virtual-health rules.
- Add objectives, cooldowns, and clear feedback.
- Ensure mechanics do not reward unsafe movement.

Exit: complete two-device virtual match loop.

## Phase 8 — Safe arena boundaries and accessibility
- Host defines and reviews a suitable play area.
- Implement gentle boundary notices and pause behavior.
- Add readable status, contrast, and non-color-only team indicators.
- Test that boundary behavior never pressures unsafe movement.

Exit: controlled boundary tests and usability review pass.

## Phase 9 — Hardening and closed test
- Full regression and security testing.
- Permission, retention, and match cleanup verification.
- Battery, thermal, and performance profiling.
- Device compatibility matrix.
- Privacy notice and user-facing limitations.
- Small closed test with informed, consenting participants.

Exit: no unresolved critical/high issues; test evidence reviewed.

## Deferred phases
- Remote internet multiplayer and dedicated hosting.
- Account system and persistent profiles.
- PostgreSQL or other remote database.
- Admin dashboard and analytics.
- iOS release.
- Cosmetics, monetization, public matchmaking, and scale.

These require a separate cost, privacy, operations, and security review. A $0 local prototype is not the same as a free production service.
