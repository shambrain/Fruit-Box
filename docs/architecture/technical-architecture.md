# Technical architecture

## Decision

Use a modular monolith for the first release. FruitBox is a local desktop companion; microservices/network services would add failure modes without a demonstrated benefit.

Use C# on .NET 10 LTS, Avalonia UI 12, SQLite and platform adapters. Windows is the first implementation target; the domain model remains portable. A native C++ helper is not a default dependency.

## Proposed solution layout

- src/FruitBox.Desktop — Avalonia app, views, view models, theme and user interaction.
- src/FruitBox.Domain — plugin identity, variants, collections, tags, commands, validation and domain events.
- src/FruitBox.Application — use cases, orchestration, search ranking and interfaces.
- src/FruitBox.Infrastructure.Sqlite — schema, migrations, repositories, FTS index and backup metadata.
- src/FruitBox.Integration.FlStudio — database discovery, read-only import, compatibility profiles and native projection.
- src/FruitBox.Platform.Abstractions — host-window, hotkey, path and accessibility contracts.
- src/FruitBox.Platform.Windows — Win32 tracking, hotkeys, DPI and guarded keyboard handoff.
- src/FruitBox.Platform.MacOS — later implementation; no stub may report unsupported capabilities as working.
- tests/FruitBox.Domain.Tests
- tests/FruitBox.Application.Tests
- tests/FruitBox.Infrastructure.Tests
- tests/FruitBox.FlStudio.Tests
- tests/FruitBox.Platform.Tests
- tests/FruitBox.EndToEnd.Tests

## Dependency direction

Domain depends on no UI, database, OS or FL assemblies. Application depends on Domain and interfaces. Infrastructure implements persistence and filesystem services. Platform adapters implement OS operations. Desktop composes services through dependency injection.

No view model may directly mutate FL files or call P/Invoke.

## Core services

- HostDiscoveryService — detects configured FL installations and running instances.
- FlDatabaseLocator — resolves active database root using user confirmation and verified discovery.
- InventoryImportService — reads FL database without loading plugins.
- PluginIdentityResolver — groups plugin variants without unsafe name-only merges.
- CatalogService — tags, collections, aliases, notes and favorites.
- SearchService — exact, prefix, token, fuzzy and filter-aware retrieval.
- SyncPlanner — deterministic reviewable file-operation plan.
- SnapshotService — captures and verifies pre-sync tree.
- SyncExecutor — executes journaled transaction only when safety preconditions hold.
- CompatibilityService — resolves host/version/platform capability profile.
- CommandRegistry — exposes safe FruitBox actions to FLow and FLDeck.
- OverlayCoordinator — controls window tracking, hide/show and focus.
- SuggestionService — optional user-approved metadata/tag suggestions.

## Data flow

1. Discover FL Studio and the user-confirmed Plugin Database.
2. Import Installed, Effects and Generators read-only.
3. Normalize plugin identities while retaining ambiguity.
4. Store records in SQLite.
5. Apply FruitBox tags, collections and aliases.
6. Search the independent catalog.
7. Build a sync preview for selected native collections.
8. Require the relevant FL instance to be confirmed closed.
9. Snapshot, stage, validate, journal, commit and verify.
10. Hand off to the native F8 picker; FL remains responsible for loading.

## Search and persistence

Use SQLite for persistent catalog data and FTS5 for full-text search when the selected SQLite provider includes it. Verify this capability at startup and provide a tested fallback. Keep indexes and ranking caches off the UI thread.

Suggested entities:
- Plugin: logical product identity, name, vendor, alias and notes.
- PluginVariant: format, platform, architecture, plugin ID, path and FL state.
- Tag and PluginTag: many-to-many tagging.
- Collection and CollectionMember: manual/smart groups and display order.
- FlDatabaseProfile: confirmed root and host/version capability.
- SyncRun, SyncOperation and BaselineFile: transaction history and conflict detection.
- CompatibilityNote and AiSuggestion: user-authored notes and optional suggestions.

## Performance budgets

Targets to measure, not claims:
- Warm command-palette response p95 under 100 ms for 5,000 plugin variants on a documented reference machine.
- No full-tree scan on the UI thread.
- Bounded, debounced file watcher queues.
- No full plugin-path enumeration on every keypress.
- Thumbnail decoding and indexing off the UI thread.
- Import is cancellable and restart-safe.
- FruitBox never consumes audio-thread time.

Publish benchmark fixtures and hardware details for any performance claim.

## Failure behavior

- Missing DB: setup/read-only mode.
- Permission denied: show path and safe next step; never auto-elevate.
- FL running/unknown: disable writes.
- Corrupt image: preserve and mark it; do not send it to the picker.
- Invalid NFO: retain opaque data; do not parse/rewrite.
- Unknown FST: retain opaque data; never manufacture.
- Migration failure: preserve prior catalog and enter recovery mode.
- Interrupted sync: consult journal and recover/rollback explicitly.
- Unsupported host version: local catalog still works; native write/handoff disabled.
