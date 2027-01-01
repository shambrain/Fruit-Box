# Interface and interaction specification

## Design goal

FruitBox should feel like a carefully designed music-production utility: compact, visual, direct and calm. It must not look like a generic administrator console. Beginner workflows stay visible; advanced controls live in Settings.

## Main window

- Top: FruitBox identity, FL Studio connection state, FLow search entry and Settings.
- Left rail: Home, FLock, Collections, FLDeck and Sync History.
- Center: plugin grid/list with filter chips and compact sort/filter controls.
- Right details pane: plugin identity, variant selector, vendor, format, FL scan/favorite state, tags, notes and actions.

Provide compact/list and visual/card layouts. Preserve geometry and density preferences. Support keyboard-only use, screen readers, high contrast and Windows text scaling.

## FLock — Organizer

- Drag-and-drop reorder inside a collection.
- Multi-select with standard modifiers.
- Add/remove multiple tags at once.
- Put one plugin in multiple collections without duplicate identity.
- Inline alias edit with validation and undo.
- Vendor, role, format, instrument/effect, FL status and favorite filters.
- Group and smart-collection creation with plain-language defaults.
- Duplicate candidates shown in a comparison view; merge requires confirmation.
- Separate Installed, FL verified, Favorite in FL and FruitBox collection indicators.

## FLow — Quick Actions

- Configurable global hotkey with conflict detection.
- Search plugins, collections and FruitBox actions together.
- Show the action verb and target clearly.
- Exact match, alias, recent and pinned results rank ahead of loose fuzzy matches.
- Advanced query syntax is optional; provide visual filters.
- Escape closes without changing the FL project.
- Enter performs only the selected, explicitly described action.
- Unknown commands never fall through into arbitrary keystrokes to FL Studio.

## FLDeck — Action surface

- User-defined pages/groups of buttons.
- Tiles represent plugin handoffs, collections, database folder shortcuts, notes or FruitBox actions.
- Reorder, resize and color-label tiles.
- Accessible target sizes and compact mode.
- Clearly distinguish FruitBox-only actions from FL handoffs.
- No Insert tile until direct insertion passes the capability gate.
- Host shortcut tiles may only use a version-tested, user-configured allowlist; never send blind key sequences or multi-step macros that depend on guessed FL focus.

## FLDock — Companion window

- Dock beside FL Studio, float, pin or auto-hide.
- Follow the selected FL instance only when enabled.
- Use OS window tracking; never reparent FL or plugin windows.
- Opening FLDock must not steal typing focus from a plugin editor unless the user explicitly invokes it.
- Hide/yield when FL is not active, a modal dialog is present or full-screen mode is detected.
- Handle monitor removal, docking changes, resolution and DPI changes.
- Provide a failsafe hotkey to hide/restore FruitBox.
- Do not claim to dock/manage FL's own floating Playlist, Mixer, Channel Rack or plugin-editor windows. Users differ: some prefer multiple floating windows/monitors, others prefer a compact surface. FruitBox should work alongside both setups.

## Setup flow

1. Welcome screen explains FruitBox is an independent companion.
2. Ask the user to locate/confirm the Plugin Database using FL Browser's context-menu Open action.
3. Import read-only and show progress.
4. Present a summary of plugin entries, variants, scan states, missing images and ambiguous identities.
5. Offer an editable starter collection template.
6. Introduce native sync only after preview and backup are explained.

Do not require a long tutorial before the first useful search.

## Settings

Basic: theme/density, hotkey/conflicts, FL profile, docking/follow and startup.

Advanced: database path/capability profile, sync/backup policy, identity rules, search ranking, diagnostics and optional local AI model.

## Errors and empty states

Every error explains what failed, whether the live FL database changed, where details are located and the safe next step. Never report success if an operation was skipped, partially copied or not verified.
