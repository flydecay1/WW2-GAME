# World War II — Historical Real-Time Strategy

An historically grounded WWII strategy game told through six national perspectives, documentary interludes, and human stories.

## Project status

**Phase:** Foundation / pre-production  
**Repository:** https://github.com/flydecay1/WW2-GAME  
**Engine:** Not selected yet  
**Playable build:** Not yet present

This repository is the source of truth. Do not describe a feature as implemented until code exists, runs, and has been tested.

## Core vision

- Six playable national campaigns: Germany, Italy, Japan, United States, Soviet Union, and United Kingdom.
- A connected global chronology from the aftermath of World War I through Japan's surrender in 1945.
- Major battles are playable; historical developments between battles are presented through documentary sequences.
- Command formations rather than micromanaging every soldier. Individual soldiers have readable behaviour, morale, roles, injuries, ammunition, and persistent identities where the simulation scope allows.
- Historically researched locations, formations, uniforms, weapons, vehicles, aircraft, equipment, and dates.
- Archival photographs, film, documents, speeches, letters, diaries, and survivor testimony with source and rights provenance.
- A serious treatment of military decisions, occupation, atrocities, civilian experiences, and the consequences of war. Historical responsibility must be represented accurately; false equivalence and propaganda are not acceptable.

## First playable milestone

Build one small, testable battlefield vertical slice before attempting the full campaign:

1. A single documented battlefield district and scenario.
2. A small force with selectable squads and simple formation orders.
3. Individual soldier navigation, cover-seeking, suppression response, casualty states, and basic combat.
4. A small destructible environment where damage changes cover and movement.
5. A minimal objective and reinforcement loop.
6. An after-action report showing unit and soldier outcomes.
7. A repeatable test scene and written acceptance criteria.

Stalingrad is a candidate for the first technical slice because it exercises urban combat systems. The exact district, date, forces, and scenario must be selected from source research before implementation.

## Development rules

- Label proposals, verified history, and implemented software distinctly.
- Do not invent historical quotations, diaries, archival captions, equipment variants, or battle outcomes.
- Fictional composite characters and reconstructed scenes must be labelled as such.
- Record sources, confidence, and commercial-use rights for historical assets.
- Do not use Google Maps imagery or other restricted material as commercial game assets.
- Do not claim the game is multiplayer-ready until networking and synchronisation are implemented and tested.
- Keep the first vertical slice deliberately small. Do not build all campaigns or battles in parallel.

## Repository map

- `docs/PROJECT_FOUNDATION.md` — scope, pillars, and production principles.
- `docs/VERTICAL_SLICE.md` — first playable milestone and acceptance criteria.
- `docs/HISTORICAL_RESEARCH_STANDARD.md` — evidence, provenance, rights, and review rules.
- `docs/TECHNICAL_DECISIONS.md` — unresolved engine and architecture decisions.

## Immediate next decisions

1. Select the engine and target platforms.
2. Confirm the first vertical-slice location and date using available historical sources.
3. Establish the smallest executable project and automated smoke test.
4. Implement one soldier, one squad, one order, and one objective before expanding the simulation.
