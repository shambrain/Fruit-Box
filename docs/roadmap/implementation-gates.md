# Implementation roadmap and release gates

## Current checkpoint

**Foundation checkpoint: research and architecture drafted.** The repository began with only the initial README. There is no runnable FruitBox application, installer or completed integration test yet. Do not describe the product as implemented.

## Gate 0 — Repository/build foundation

Deliver .NET 10 solution, Avalonia shell, Domain/Application/Infrastructure/Platform boundaries, formatting/analyzers, central package versions, CI, SQLite migration baseline and structured logging.

Acceptance:
- Clean clone builds and tests.
- Domain contains no Windows-only API.
- CI gives clear build/test results.
- No admin permission required.

## Gate 1 — Read-only discovery

Deliver user-confirmed root selection, multi-profile discovery, read-only Effects/Generators/Installed indexing, BMP validation, opaque FST/NFO retention, variant/duplicate candidate model, cancellable import and diagnostics.

Acceptance:
- No file changes during discovery.
- Fixtures cover missing folders, corrupt images, Unicode, case collisions and permission errors.
- States distinguish discovered, installed, verified, favorite and unknown.
- Works when FL is closed or database is missing.

## Gate 2 — FLock catalog

Deliver tags, aliases, notes, collections, smart filters, manual order, multi-select, FTS search and list/card layouts.

Acceptance:
- Multiple collection membership does not duplicate plugin identity.
- Ambiguous variants are visible and not auto-merged.
- 5,000-variant benchmark meets published warm-search target on a documented machine.
- User edits survive restarts and schema upgrades.

## Gate 3 — Safe native projection

Deliver sync planner, preview, snapshot, hash manifest, journal, verification, copy-based projection into Effects/Generators, rollback and interruption recovery.

Acceptance:
- Never writes Installed or plugin binaries.
- No write if FL state/path identity is uncertain.
- No default pruning.
- Injected failure leaves original tree intact or enters explicit recovery.
- Tested against a recorded FL 2026.2.3 profile using a disposable database.

## Gate 4 — FLow, FLDeck and FLDock

Deliver command palette, action deck, Windows window tracking, docked/floating mode, F8 filtered handoff, hotkey conflicts and failsafe.

Acceptance:
- Keystrokes go to FL only after user action and foreground verification.
- Modal dialogs/editor focus cancel handoff.
- Test 100%, 125%, 150%, 200% DPI; mixed monitor setups, monitor removal, taskbar placements and multiple FL instances.
- Standalone main window works if window tracking is unavailable.

## Gate 5 — AI suggestions and FLCrate

Deliver optional local tag/role suggestions and archive export/import with versioned manifest. Never include plugin binaries. Optional preset/image assets need explicit opt-in.

Acceptance:
- Core product works offline without a model.
- Suggestions are explained and user-approved.
- Archive paths, sizes, hashes and schema are validated before import.

## Gate 6 — FLRack and macOS

Deliver chain/rack recipes only after tested native preset handoff. Build the macOS adapter with actual database discovery, sync, window and UI tests.

Acceptance:
- Never claim a recipe changes live routing unless supported and tested.
- Test case-sensitive and case-insensitive macOS volumes.
- Do not advertise a platform just because the portable UI compiles.

## Release discipline

Use feature branches and reviewable PRs. Cite sources or reproducible tests for integration claims. Every release includes compatibility matrix, migration/rollback notes and known limits. A green compile alone is not sufficient. Keep planned, implemented, tested and unsupported states distinct.
