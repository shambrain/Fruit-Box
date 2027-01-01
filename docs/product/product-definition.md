# Product definition

## One-sentence definition

FruitBox is a fast, personal creative control center for FL Studio that organizes the plugins and actions a producer already owns, then brings the right tool within reach without disturbing the DAW.

## User problem

A producer may own hundreds of instruments and effects. FL Studio can scan and list them, create favorite entries and use user-editable folder categories, but personal organization is spread across multiple screens and filesystem operations. Duplicate formats, vendor bundles, confusing categories and missing thumbnails add maintenance. Searching a plugin is separate from searching an action or custom collection.

FruitBox should reduce friction without asking users to learn a new DAW or complicated management system.

## Product principles

- FL Studio remains the host; FruitBox is optional.
- One canonical catalog stores user tags, aliases, groups, order, notes and recent history.
- Native FL folders are a compatibility projection, not the canonical database.
- Beginner workflows stay visible; advanced features live in Settings.
- Local-first: inventory, paths, tags and usage history remain on-device by default.
- Preview, backup, conflict detection and rollback are core capabilities.
- No real-time audio path or plugin-host role.

## First release

### FLock — Plugin Organizer
- Read-only discovery of the FL Plugin Database and scanned inventory.
- Unified plugin/variant records.
- Instrument/effect classification, vendor, format, architecture, FL verification and favorite state.
- Custom groups, nested collections, many-to-many tags, aliases, notes and manual ordering.
- Multi-select, bulk tagging, drag-and-drop inside FruitBox.
- Smart collections with deterministic filters.
- List and card views.
- Missing, duplicate, ambiguous and unverified states.

### FLow — Quick Actions
- Configurable global hotkey and conflict detection.
- Search plugins, collections, aliases, tags, notes and FruitBox actions.
- Exact/fuzzy ranking and recents.
- Clear outcomes: open FruitBox view, reveal in FL picker, open database folder or display compatibility guidance.

### FLDeck — Action surface
- Pinned plugins, collections and safe actions as visual buttons.
- User-created pages and groups.
- Keyboard navigation and accessible target sizes.
- No “direct insert” promise before integration proof.

### FLDock — Companion shell
- Main, compact docked and floating/always-on-top modes.
- Optional follow-FL behavior.
- Focus, modal-dialog, monitor and DPI awareness.
- Never reparent FL or plugin windows.

## Later

- FLCrate: export/import user-authored collection packs; no plugin binary distribution. Preset/image assets require explicit opt-in and validation.
- FLRack: saved chain/rack recipes, initially as a library/guide; native insertion only after tested handoff.
- Optional local AI tag suggestions and natural-language plugin discovery.
- macOS companion/sync adapter.
- Browser/sample/project shortcuts after plugin workflow is stable.

## Deferred or rejected

- **FLBay live patchbay:** deferred. A diagram is not a routing API; do not imply live Mixer routing can be changed through undocumented mechanisms.
- **Junction profile swapping:** rejected as default. It requires replacing/renaming native roots and has inconsistent refresh behavior across menus.
- **Plugin binary scanner/host:** rejected. FL's scanner is authoritative.
- **In-process extension, memory hook or binary patch:** prohibited.
- **Automatic repair of third-party GUIs:** unsupported by the evidence.
- **Cloud AI by default:** rejected due to private plugin ownership and filesystem metadata.

## Success measures

- A new user can import and search their catalog without understanding the database filesystem.
- One plugin can belong to several collections without duplicate identity records.
- Native sync is previewable, recoverable and never touches Installed.
- A command palette can find a plugin or FruitBox action in a large library without blocking the UI.
- Read-only mode remains available when FL runs, version is unknown or database path cannot be verified.
- FruitBox remains useful after FL is closed or FruitBox is uninstalled.
