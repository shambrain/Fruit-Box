# Technical architecture

## Decision

Use a modular monolith for the first release. FruitBox is a local desktop companion; microservices/network services would add failure modes without a demonstrated benefit.

Use C# on .NET 10 LTS, Avalonia UI 12.2.2 (the latest stable release verified on 2027-01-01), SQLite and platform adapters. .NET 11 STS exists, but .NET 10 LTS is selected for its longer support lifecycle. Windows is the first implementation target; the domain model remains portable. A native C++ helper is not a default dependency.

## Proposed solution layout

- src/FruitBox.Desktop — Avalonia app, views, view models, theme and user interaction.
- src/FruitBox.Domain — plugin identity, variants, collections, tags, commands, validation and domain events.
- src/FruitBox.Application — use cases, orchestration, search ranking and interfaces.
- src/FruitBox.Infrastructure.Sqlite — schema, migrations, repositories, FTS index and backup metadata.
- src/FruitBox.Integration.FlStudio — database discovery, read-only import, compatibility profiles and native projection.
- src/FruitBox.Platform.Abstractions — host-window, hotkey, path and accessibility contracts.
- src/FruitBox.Platform.Windows — Win32 tracking, hotkeys, DPI and guarded keyboard handoff.
- src/FruitBox.Platform.MacOS — later implementation; no stub may report unsupported capabilities as working.
- src/FruitBox.AI.Abstractions — provider-neutral capability, structured generation and optional embedding interfaces.
- src/FruitBox.AI.Ollama — optional local HTTP provider adapter.
- src/FruitBox.AI.OnnxRuntime — optional local .NET inference adapter, added only after model/provider compatibility tests.
- tests/FruitBox.Domain.Tests
- tests/FruitBox.Application.Tests
- tests/FruitBox.Infrastructure.Tests
- tests/FruitBox.FlStudio.Tests
- tests/FruitBox.Platform.Tests
- tests/FruitBox.AI.Tests
- tests/FruitBox.EndToEnd.Tests

## Dependency direction

Domain depends on no UI, database, OS, AI SDK or FL assemblies. Application depends on Domain and interfaces. Infrastructure implements persistence and filesystem services. Platform adapters implement OS operations. AI adapters implement only the AI abstractions and receive bounded, user-approved data transfer objects. Desktop composes services through dependency injection.

No view model may directly mutate FL files, call P/Invoke or call a model SDK.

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
- SuggestionService — accepts validated, user-approved AI suggestions; has a deterministic no-AI fallback.
- AiPolicyService — constrains provider inputs, structured outputs, privacy and consent.

## Data flow

1. Discover FL Studio and the user-confirmed Plugin Database.
2. Import Installed, Effects and Generators read-only.
3. Normalize plugin identities while retaining ambiguity.
4. Store records in SQLite.
5. Apply FruitBox tags, collections and aliases.
6. Search the independent catalog using deterministic search.
7. Optionally augment results using validated local AI query intent/embeddings.
8. Build a sync preview for selected native collections.
9. Require the relevant FL instance to be confirmed closed.
10. Snapshot, stage, validate, journal, commit and verify.
11. Hand off to the native F8 picker; FL remains responsible for loading.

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

AI outputs do not become authoritative catalog fields until approved. The user can disable or remove all AI model adapters without losing core functionality.

## Desktop platform support

Avalonia 12.2.2 is the dependency baseline, but framework platform claims do not substitute for FruitBox's own tests. The current Avalonia platform matrix identifies Windows 10 22H2 (build 19045) as Tier 2 and Windows 11 22H2/24H2 as Tier 1. Gate 0 must include actual DPI, multi-monitor, accessibility and window activation tests on the supported Windows baseline. Do not advertise a platform based only on compilation.

## Performance budgets

Targets to measure, not claims:
- Warm command-palette response p95 under 100 ms for 5,000 plugin variants on a documented reference machine.
- No full-tree scan on the UI thread.
- Bounded, debounced file watcher queues.
- No full plugin-path enumeration on every keypress.
- Thumbnail decoding and indexing off the UI thread.
- Import is cancellable and restart-safe.
- FruitBox never consumes audio-thread time.
- AI calls never block keyboard search; show a separate cancellable suggestion state.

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
- AI provider missing/timeout/malformed output: deterministic search remains available; discard invalid suggestion without changing catalog.
