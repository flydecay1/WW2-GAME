# First Playable Vertical Slice

## Purpose
Prove that the core battlefield loop is fun, legible, technically feasible, and extensible before building campaign content.

## Candidate setting
A compact urban sector of Stalingrad is a candidate because it can test infantry movement, buildings, cover, suppression, line of sight, rubble, casualties, and close-range combat. This is not yet a historically approved scenario. The exact district, date, units, strength, objectives, and map boundaries require primary/authoritative source research.

## Minimum playable scope
- One small map with a documented layout and clearly marked uncertainty.
- Two opposing forces with a limited number of squads.
- Selectable friendly squads.
- A small order set: move, hold, take cover, fall back, and attack a designated area or visible enemy.
- Individual soldier navigation and local decision-making.
- Basic weapon firing, hit resolution, suppression, morale response, and casualty state.
- Simple ammunition and resupply representation.
- One objective with a clear victory/defeat condition.
- A small number of destructible structures; destruction must affect cover or navigation, not just visuals.
- An after-action screen listing objectives and soldier/unit outcomes.

## Explicitly out of scope for this slice
- Full campaign and all six factions.
- Hundreds or thousands of fully simulated soldiers.
- Aircraft, naval warfare, strategic map, and full logistics simulation.
- Multiplayer, until the single-player simulation is stable and its networking requirements are designed.
- Fully realistic ballistics or exhaustive equipment rosters.
- Final-quality archival documentary system.
- Complete city reconstruction or fully destructible city.

## Acceptance criteria
1. The project launches from a clean checkout using documented instructions.
2. A player can select a squad and issue each supported order.
3. Soldiers navigate around obstacles and do not routinely become stuck in the test layout.
4. Soldiers seek available cover when ordered or when their behaviour state requires it.
5. Incoming fire can produce a measurable suppression response.
6. Casualties are represented consistently and removed from active combat behaviour.
7. Destruction changes at least one tactical property: cover, line of sight, or traversability.
8. The objective can be won and lost, and the result is repeatable.
9. The after-action report matches the simulation state.
10. A smoke test or reproducible manual test checklist is included.

## Build sequence
### Slice A — executable foundation
Create the engine project, input, camera, test map, build/run instructions, and smoke test.

### Slice B — soldier and squad
Implement one soldier controller, squad membership, selection, and one move order. Add tests for order assignment and navigation.

### Slice C — combat loop
Add opposing units, target acquisition, firing, damage, suppression, morale, and casualty states.

### Slice D — battlefield interaction
Add cover queries, line of sight, destructible test structures, rubble state, and tactical consequences.

### Slice E — mission loop
Add objective logic, reinforcements only if essential, battle completion, and after-action report.

### Slice F — research validation
Replace placeholder map and equipment with reviewed, sourced scenario data. Record source and confidence metadata.

## Performance approach
Use full individual simulation for nearby, tactically relevant units. Distant formations may use lower-frequency or abstract simulation. Establish measurable performance budgets after choosing engine, target hardware, map size, and unit count; do not invent performance guarantees before profiling.
