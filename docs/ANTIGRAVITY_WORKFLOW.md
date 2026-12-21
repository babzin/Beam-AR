# Antigravity Workflow — Beam AR

## Purpose

Antigravity is the implementation agent inside Visual Studio Code. It must work from the repository's current state and the phase-specific instructions supplied by the project owner/technical reviewer.

## Required behavior for every task

1. Read the root README and relevant documents under `docs/`.
2. Inspect the current repository and git status before editing.
3. Confirm the exact phase, scope, acceptance criteria, and files likely to change.
4. Do not implement future phases or add speculative infrastructure.
5. Do not add paid services, API keys, credentials, analytics SDKs, or new packages without approval.
6. Preserve existing behavior unless the task explicitly changes it.
7. Make the smallest coherent change.
8. Add or update tests with the implementation.
9. Run the relevant tests and build commands; never claim a test passed if it was not run.
10. Review the final diff for accidental changes, generated files, secrets, and unrelated formatting.
11. Update documentation when architecture, setup, or behavior changes.
12. Report failures and uncertainty honestly.

## Required completion report

Antigravity must return:

- Task and phase completed.
- Summary of implementation.
- Files created, modified, and deleted.
- Dependencies/packages added, with version and license.
- Commands run and their actual results.
- Tests run, including pass/fail/skip counts.
- Build result and tested device/editor configuration.
- Security/privacy checks performed.
- Known bugs, limitations, and untested paths.
- Any decisions that require owner approval.

## Stop conditions

Stop and ask for review instead of guessing when:
- A requirement conflicts with the architecture or safety/privacy commitments.
- A package requires payment, a credit card, or unclear licensing.
- A change would expose camera data or participant information.
- A proposed implementation requires facial recognition or bystander tracking.
- The current repository contains uncommitted work or unexpected changes.
- A destructive operation, force push, or broad rewrite appears necessary.

## Review loop

Antigravity's completion report is not proof of correctness. The reviewer inspects the repository diff, checks the implementation against acceptance criteria, and requests corrections where necessary. A phase is accepted only after the evidence is reviewed.
