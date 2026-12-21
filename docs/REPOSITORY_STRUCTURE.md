# Beam AR — Repository Structure

This is the intended structure. Directories are introduced when their phase begins; do not generate empty Unity projects or placeholder source code merely to make the tree look complete.

```text
Beam-AR/
├── README.md
├── .gitignore
├── .editorconfig
├── LICENSE                 # Add only after owner selects a license
├── docs/
│   ├── PRODUCT_REQUIREMENTS.md
│   ├── ARCHITECTURE.md
│   ├── REPOSITORY_STRUCTURE.md
│   ├── DATA_MODEL.md
│   ├── PRIVACY_SECURITY.md
│   ├── TEST_STRATEGY.md
│   ├── ROADMAP.md
│   └── decisions/
│       ├── ADR-0001-platform-and-engine.md
│       ├── ADR-0002-multiplayer-topology.md
│       ├── ADR-0003-player-association-and-privacy.md
│       └── ADR-0004-zero-cost-policy.md
├── apps/
│   └── mobile/             # Unity project; generated in implementation phase
│       ├── Assets/
│       │   ├── Art/
│       │   ├── Audio/
│       │   ├── Materials/
│       │   ├── Prefabs/
│       │   ├── Scenes/
│       │   ├── Scripts/
│       │   │   ├── App/
│       │   │   ├── Camera/
│       │   │   ├── AR/
│       │   │   ├── Perception/
│       │   │   ├── Association/
│       │   │   ├── Networking/
│       │   │   ├── Match/
│       │   │   ├── UI/
│       │   │   └── Privacy/
│       │   ├── Settings/
│       │   └── Tests/
│       │       ├── EditMode/
│       │       └── PlayMode/
│       ├── Packages/
│       ├── ProjectSettings/
│       └── README.md
├── packages/               # Add only when code/contracts are genuinely shared
│   └── contracts/
├── services/               # Deferred; no service required for first local prototype
│   └── match-server/
├── tools/
│   ├── scripts/
│   └── validation/
└── infra/                  # Deferred until hosting is approved
```

## Naming and code organization

- C# namespaces follow `BeamAR.<Area>`.
- Types use PascalCase; private fields use the project's agreed C# convention consistently.
- One primary public type per file unless a small related type is intentionally colocated.
- Avoid a giant manager class. Keep UI, game rules, networking, tracking, and privacy responsibilities separate.
- Use interfaces at unstable boundaries (perception, networking, spatial alignment), not for every class.
- Do not introduce microservices for a small prototype.

## Unity asset organization

- Keep Unity-generated metadata files in version control.
- Do not commit `Library/`, `Temp/`, `Obj/`, build outputs, caches, or local editor state.
- Keep scenes and prefabs in named folders; avoid dumping all assets into `Assets/`.
- Use assembly definitions only when the project has enough code/tests to benefit from clear assembly boundaries.
- Avoid large binary assets until the gameplay prototype needs them.

## Branching

- `main`: reviewed, buildable project state.
- `feature/<short-name>`: focused implementation work.
- `fix/<short-name>`: isolated corrections.
- Prefer pull requests for substantial changes. Never force-push or overwrite unrelated work.
