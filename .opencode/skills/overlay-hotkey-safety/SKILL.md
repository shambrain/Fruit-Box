---
name: overlay-hotkey-safety
description: Implement a respectful desktop companion window and safe global keyboard handoff.
---

# Overlay and hotkey safety

- Use OS window-tracking APIs through a platform adapter; do not inject code.
- Keep the companion in a separate top-level window.
- Never reparent or resize FL Studio or plugin windows without an explicit independently tested feature.
- Track exact configured FL executable/instance, not only a process name.
- Register hotkeys through documented OS APIs and report conflicts.
- Send a host shortcut only after user action and verified foreground/focus.
- Abort if a modal dialog, text editor or plugin window makes the target ambiguous.
- Do not use coordinate automation as primary integration.
- Respect display scaling, monitor topology, taskbars and full-screen mode.
- Keep failsafe hide/restore available.
