# FruitBox — repository-wide agent instructions

## Mission

Build FruitBox as a polished, non-invasive FL Studio sidekick, starting with plugin organization. FL Studio remains the audio host and authority for loading and verifying plugins.

## Before implementing

1. Read README.md and relevant docs in docs/.
2. Inspect the entire repository before creating/moving projects; preserve existing working code, history and user changes.
3. Verify current FL release from Image-Line. Research baseline is 2027-01-01 / FL Studio 2026.2.3; it may no longer be current.
4. Read the current official manual pages before relying on Plugin Database, Plugin Manager, MIDI scripting or External Tools.
5. Separate official facts, community reports and hypotheses.
6. Build a minimal end-to-end vertical slice before expanding scope.

## Non-negotiable integration safety

- No DLL injection, memory modification, binary patching or plugin hosting.
- Never write to Installed inventory, plugin binaries, search paths, FL installation folder or project files.
- Default to read-only import.
- Writes are restricted to confirmed Effects/Generators favorite trees and require FL confirmed closed.
- Unknown process state means read-only.
- Every write needs preview, verified snapshot, hashes, transaction journal and rollback.
- Never silently delete or overwrite user-created files.
- Never use junctions/symlinks to replace Effects/Generators roots as the normal collection design.
- Treat FST as opaque state; NFO as opaque until a versioned parser is fixture-tested; validate BMP.
- Do not send keystrokes unless user initiated a supported action and the exact FL window is verified foreground.
- Never change DPI, wrapper bridge settings, FL startup settings or shortcuts automatically.

## Engineering standards

- Domain independent of UI, SQLite, OS APIs and FL.
- Small typed interfaces, explicit boundaries and asynchronous I/O.
- Cancellation and bounded work queues.
- Never block UI with directory enumeration, image decoding or index rebuilds.
- Handle traversal, symlinks/reparse points, Unicode, case sensitivity, access denied, locked files and stale profiles.
- Use stable identifiers; filename-only identity is insufficient.
- Backups outside live FL database and verified before writes.
- Errors include actionable context; do not log private catalog/path data remotely.
- AI optional, local-first, transparent and user-approved.

## UX standards

- Beginner-friendly defaults; advanced options in Settings.
- Keyboard navigation, accessible names, reliable focus and high-DPI layout.
- Distinguish FruitBox-only from FL handoff actions.
- Never show Insert/Route/Automate without proven support.
- Make recovery visible.

## Workflow

- Feature branches and small reviewable commits.
- Tests before changes to sync, identity, search or OS integration.
- Run formatting, analyzers, unit/integration/E2E tests after changes.
- Report exact commands and results; never claim an unrun test passed.
- Update compatibility docs when behavior changes.
- Do not add unused frameworks/projects/native helpers.
- Keep the app buildable after each meaningful change.

## Definition of done

Implementation, tests, UI states, failure handling, docs and compatibility notes must all be complete. A compile alone is not done.
