# Plugin Database synchronization and recovery

## Default mode

FruitBox starts read-only. Synchronization is an explicit user action for selected collections. The native FL database is not FruitBox's canonical organization store.

## Allowed write scope

Only the confirmed user's favorite/category trees:
- Effects
- Generators

Never write:
- Installed
- FL Studio installation folders
- Plugin binaries or plugin installation directories
- VST/CLAP/AU search paths
- FL settings or project files
- Any path outside the user-confirmed root

## Source assets

Image-Line documents .fst as saved default plugin state, .bmp as the Plugin Picker thumbnail (8-bit RGB BMP in the manual) and .nfo as FL Studio information.

MVP rules:
- Treat FST as opaque binary state. Copy only a matched existing file; never generate or patch its bytes.
- Treat NFO as opaque until a supported schema is tested against versioned fixtures.
- Validate BMP format, decode, dimensions and size. Never rename PNG/JPEG to .bmp.
- Preserve existing entries and missing-thumbnail states; do not fabricate assets.
- Match sibling files by verified normalized basename, not substring guessing.

## Sync prerequisites

All must be true:
1. User selected/confirmed the database root.
2. Root still resolves to the same canonical path and expected structure.
3. Every relevant FL instance is confirmed closed.
4. Process/path inspection is not denied or uncertain.
5. Current FL version has a tested write capability profile.
6. Complete preview is generated and approved.
7. Snapshot and manifest/hash verification succeeded.
8. No concurrent sync is active and no external changes conflict.

If any precondition fails, sync is disabled. Browse/search/export report remain usable.

## Path safety

- Canonicalize paths and reject traversal outside selected root.
- Resolve symlinks and Windows reparse points; reject paths that escape root.
- Reject cloud-synced, network and removable locations unless separately tested and explicitly supported.
- Handle case-sensitive/case-insensitive filesystems, Unicode, reserved names, collisions and long paths.
- Never assume a standard Documents path or auto-elevate privileges.

## Preview

Show each exact source/destination operation:
- Create category directory.
- Copy matched favorite assets.
- Copy matched thumbnail/info siblings.
- Retain existing and untracked files.
- Rename/move only when explicitly selected.
- Delete only in separate opt-in prune.

Default behavior is copy-based. A plugin may appear in multiple native categories through duplicated entries, but its source state remains unchanged.

## Snapshot and transaction journal

Before writing:
- Snapshot affected Effects/Generators trees outside the live database.
- Record relative paths, size, SHA-256 and relevant file metadata.
- Verify every snapshot file against its manifest.
- Create a journal containing operation ID, source hashes, destinations, staged paths, backup references and operation state.

Execution:
1. Revalidate preconditions and source hashes.
2. Stage files on destination volume where practical.
3. Verify copied bytes.
4. Apply per-file atomic replacement/rename where supported.
5. Update journal after each durable step.
6. Verify final tree against planned result.
7. Mark committed only after all checks pass.

A multi-directory operation is not globally atomic. Journal and snapshot provide rollback/recovery across partial failure.

## Conflict detection

Use a three-way comparison: last-synced baseline, current live tree and desired FruitBox projection. If the user edited/removed a file since last sync, surface a conflict. Never overwrite externally changed data silently. Preserve untracked files. Never auto-prune.

## Rollback and recovery

- Restore snapshot and verify hashes.
- Retain backups after success.
- If recovery is interrupted, inspect journal and offer resume rollback or preserve current tree for manual recovery.
- Keep sync logs user-visible.
- Export manifest/report for diagnosis.

## Safety tests

Use generated temporary directories only:
- Permission denied, file locked, disk full, process termination.
- Source removed or root changed between preview/commit.
- FL running, multiple instances, unknown process state.
- Hash mismatch, user conflict, symlink/reparse escape.
- Case-only collision and Unicode names.
- Corrupt BMP and unexpected siblings.
- Interrupted transaction and rollback failure.

A rollback failure must enter explicit recovery mode and never report success.
