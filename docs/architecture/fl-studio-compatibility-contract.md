# FL Studio compatibility and integration contract

## Supported public surfaces

FruitBox uses only user-level documented surfaces:
1. The user's FL Studio Plugin Database folder structure.
2. The documented F8 Plugin Picker, typing filter and keyboard navigation.
3. Normal OS file dialogs, filesystem events and documented window APIs.
4. FL Studio External Tools configuration as optional launch/startup integration.
5. MIDI Controller Scripting API only for a future controller feature that maps to documented functions.

References:
- https://www.image-line.com/fl-studio-learning-content/fl-studio-online-manual/html/browser.htm
- https://www.image-line.com/fl-studio-learning-content/fl-studio-online-manual/html/envsettings_files.htm
- https://www.image-line.com/fl-studio-learning/fl-studio-online-manual/html/basics_externalplugins.htm
- https://www.image-line.com/fl-studio-learning/fl-studio-online-manual/html/plugins_supported.htm
- https://www.image-line.com/fl-studio-learning/fl-studio-online-manual-de/html/midi_scripting.htm

## Plugin Database model

Image-Line documents:
- Effects and Generators are favorite/category trees used by Plugin Picker and native Add menus.
- Installed is the scanned inventory grouped by Effects and Generators.
- A favorite entry can include .fst (saved default plugin state), .bmp thumbnail and .nfo information.
- An item can be saved in multiple categories.
- The database is a standard folder that users can reorganize.

Effects and Generators are FruitBox projection targets. Installed is always read-only.

## Database path discovery

Never assume the active path is exactly Documents/Image-Line/FL Studio/Presets/Plugin database. Image-Line lets users change the User data folder and documentation describes locations differently across pages/versions.

Preferred discovery:
1. Ask the user to open FL Studio Browser, right-click Plugin Database and choose Open. The user selects/confirms that root in FruitBox.
2. Read documented user-data settings only as a secondary hint.
3. Detect common paths only as candidates and display them for confirmation.
4. Verify expected Effects, Generators and Installed structure.
5. Revalidate canonical path, filesystem identity and contents before every write.

Support multiple FL installations and profiles. Do not assume the first detected process is the only active instance.

## Plugin formats and platforms

- Windows FL Studio: VST1/2, VST3, CLAP and FL native.
- macOS FL Studio: VST1/2, VST3, AU, CLAP and FL native.
- Store platform, architecture and format per plugin variant.
- Windows path aliases must not leak into the portable domain model.
- macOS sync/overlay is not shipped until built and tested on macOS.

## Plugin Picker handoff

Image-Line documents F8, typing to narrow the picker, arrow keys for plugin/category navigation, drag-and-drop to a location and double-click to load an instrument into a new channel or effect into the selected Mixer Track.

MVP:
- Require a verified active FL window.
- User chooses Reveal in FL.
- If the plugin is in a synchronized favorite category, FruitBox opens the picker and may type a query only after the user enables native keyboard handoff.
- Leave the filtered result visible; user completes selection/drag/drop or double-click.
- Never send keystrokes if FL is not foreground.
- Cancel if a modal dialog, text field or third-party plugin editor has focus.
- Do not assume undocumented Enter behavior or use guessed screen coordinates.

Direct insert is a separate capability gate requiring version-pinned proof, accessibility tests and a reliable fallback.

## External Tools integration

The File Settings manual documents External Tools and options including launch with path, launch with file and launch at startup. Offer a setup guide to add FruitBox; do not silently edit FL settings or startup behavior.

## MIDI scripting boundary

The MIDI Controller Scripting API uses Python and exposes controller/device functions. It is not a universal API for every window or arbitrary menu. Do not invent unsupported host-control functions.

## Forbidden integration

- DLL injection, memory modification or binary patching.
- Reparenting FL or third-party plugin windows.
- Loading third-party plugin binaries inside FruitBox.
- Writing Installed, plugin binary directories, VST paths, FL install folder or project files.
- Junction/symlink replacement of Effects/Generators as a standard operation.
- Silent FL configuration, shortcut, MIDI or startup changes.
- Coordinate-only automation as a critical path.
- Automatic changes to OS/FL DPI or wrapper bridge settings.

## Version capability profile

For every tested release, record exact version, OS/build, architecture, DB path/structure, picker open/filter behavior, image validation, refresh behavior, multi-instance behavior, overlay/DPI behavior, sync/rollback results and known issues.

Unknown FL versions remain read-only. Native writes/automation are disabled until a tested capability profile exists.
