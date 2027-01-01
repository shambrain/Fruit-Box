# FruitBox

FruitBox is an unofficial, non-invasive creative workflow companion for FL Studio. Its first mission is to make plugin discovery, organization and retrieval dramatically easier without changing FL Studio's audio engine or replacing its native workflows.

**Research baseline:** 2027-01-01. The latest public release shown in Image-Line's release history at this snapshot is FL Studio 2026.2.3 (2026-12-21).

**Repository status:** research, product definition, architecture, safety contracts and OpenCode execution guidance. No runtime application has been implemented yet. These documents are the foundation for implementation, not a claim that a working application exists.

## Product promise

- A single searchable catalog for installed plugins, variants, user tags, collections and notes.
- Fast retrieval through a command palette and configurable action deck.
- An optional companion window that behaves like a respectful sidekick.
- Controlled synchronization of selected collections into FL Studio's native Plugin Database.
- Local-first operation, previewable changes, backups and recoverable synchronization.

FruitBox never patches FL Studio, injects code, changes process memory, loads third-party plugin binaries or edits plugin installation files.

## Product areas

| Name | Purpose | Delivery |
|---|---|---|
| **FLock** | Main plugin organizer: groups, tags, smart collections, filters and plugin details. | First module |
| **FLow — Quick Actions** | Global command palette for plugins, collections and FruitBox actions. | First module |
| **FLDeck** | Customizable button-based launch and workflow surface. | First module |
| **FLDock** | Docked/floating companion shell that follows FL Studio without embedding in its process. | First module |
| **FLCrate** | Portable user-authored collection packs; never redistributes plugin binaries. | Later |
| **FLRack** | Reusable effect-chain/instrument-rack recipes, subject to tested native preset handoff. | Later |
| **FLBay** | Live routing/patchbay concept. Deferred until a supported, tested FL control surface exists. | Deferred |

## Recommended technology

- C# on **.NET 10 LTS**. .NET 11 is available as STS, but the project chooses LTS for the longer support horizon.
- **Avalonia UI 12.2.2** as the January 1, 2027 verified stable baseline; update only after checking release notes and UI/platform regression tests.
- SQLite for local state; use FTS5 for indexed search when the shipped SQLite build supports it.
- Platform-specific adapters for window tracking, hotkeys, accessibility and host handoff.
- No C++ helper unless a measured, tested native API requirement cannot be met safely from .NET.

Windows is the first implementation target. The domain model and data formats remain platform-neutral. Avalonia lists Windows 10 22H2 as Tier 2; Windows 10 compatibility must be tested explicitly. macOS is a later integration gate, not an untested promise.

## Read these documents

1. [Research and evidence](docs/research/2027-01-01-fl-studio-user-research.md)
2. [Product definition](docs/product/product-definition.md)
3. [Technical architecture](docs/architecture/technical-architecture.md)
4. [FL Studio integration contract](docs/architecture/fl-studio-compatibility-contract.md)
5. [AI assistance boundary](docs/architecture/ai-assistance-boundary.md)
6. [Safe database synchronization](docs/architecture/plugin-database-sync-safety.md)
7. [Interface specification](docs/ux/interaction-and-interface-spec.md)
8. [Implementation gates](docs/roadmap/implementation-gates.md)
9. [OpenCode instructions](AGENTS.md)

## Safety principles

1. Read-only inventory is the default.
2. Never write to Installed, plugin binary folders, FL Studio installation folders or custom VST search paths.
3. Never sync while FL Studio is running or its state is uncertain.
4. Every write requires a preview, verified backup, transaction journal and rollback path.
5. Never infer plugin identity from filename alone where stronger metadata exists.
6. Never claim direct insertion, routing or parameter control until a specific handoff passes real-version integration tests.
7. AI suggestions are optional, local-first, explainable and never auto-applied.

## Non-affiliation

FruitBox is an independent community project. It is not affiliated with, endorsed by or supported by Image-Line. FL Studio and related product names belong to their respective owners.
