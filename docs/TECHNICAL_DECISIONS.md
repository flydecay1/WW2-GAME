# Technical Decisions and Open Questions

No engine or language is confirmed in this repository yet. Do not assume a previous prototype or engine version exists unless it is verified in source control.

## Decisions required before implementation

| Decision | Status | Required evaluation |
|---|---|---|
| Engine | Open | 3D/isometric rendering, navigation, physics, destructibility, tooling, performance, licensing, AI-assisted workflow |
| Primary language | Open | Engine support, iteration speed, maintainability, profiling |
| Target platforms | Open | Minimum PC specification and scalability targets |
| Camera | Proposed isometric / elevated tactical camera | Readability, zoom range, occlusion handling |
| Simulation scale | Open | Local full simulation versus distant abstraction |
| Networking | Architecture requirement, implementation deferred | Determinism, authority model, replication cost |
| Data format | Open | Versionable scenario and historical asset data |
| Build automation | Open | Clean build and smoke-test workflow |

## Engine evaluation
Evaluate at least Godot and Unreal against a small technical test rather than choosing based on reputation. The test should include:
- 3D terrain and an elevated/isometric camera.
- Dozens of animated characters.
- Navigation around obstacles.
- Basic line-of-sight queries.
- A destructible building that changes collision and cover.
- Profiling on intended minimum hardware.
- Headless or automated test support where practical.
- Export and source-control workflow.

Unity may also be considered if its current licensing and workflow are acceptable to the project owner.

## Architecture principles
- Separate simulation state from presentation wherever practical.
- Use data-driven scenario definitions for units, equipment, objectives, and map metadata.
- Keep historical source/provenance data separate from runtime combat tuning.
- Use stable IDs for soldiers, units, equipment and scenario entities.
- Make save/replay and after-action data possible from the beginning.
- Profile before increasing unit counts or simulation complexity.
- Design networking constraints early, but do not claim multiplayer readiness until tested.

## Decision log
Record each accepted decision with date, alternatives considered, evidence, consequences, and migration cost. Until a decision is accepted, label it OPEN rather than silently treating a suggestion as final.
