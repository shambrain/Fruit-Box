# ADR-0002: Out-of-process, non-invasive FL integration

- Status: Accepted
- Date: 2027-01-01

## Context

FL Studio exposes user-level integration surfaces: Plugin Database, picker keyboard workflow, External Tools and MIDI controller scripting. The executable, plugin wrapper and native project state are not FruitBox extension points.

## Decision

FruitBox runs out of process. It reads the Plugin Database, maintains its own catalog and writes only an explicitly selected, backed-up projection to favorite Effects/Generators trees when FL is confirmed closed.

For launch, FruitBox may open documented F8 Plugin Picker and narrow it with typing after user action and foreground verification. The user completes insertion through FL's own UI.

## Rejected

- DLL injection, memory patching and binary hooks.
- Live database mutation while FL is open.
- Replacing Effects/Generators with junctions as a standard feature.
- Loading plugins inside FruitBox.
- Undocumented command messages or coordinate-only automation.
- Silent editing of FL settings, shortcuts or startup items.

## Consequences

The first release is a companion and organizer, not a replacement plugin host. Direct one-click insertion may be considered only after a documented API or stable tested handoff is proven and version-gated.
