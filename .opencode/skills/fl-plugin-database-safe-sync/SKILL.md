---
name: fl-plugin-database-safe-sync
description: Safely inspect, preview, synchronize and roll back FL Studio Plugin Database favorite folders.
---

# FL Plugin Database safe sync

Use whenever FruitBox reads or writes the native Plugin Database.

## Required sequence

1. Read current integration contract and current Image-Line manual.
2. Confirm user-selected root and verify Effects, Generators and Installed.
3. Import read-only first.
4. Keep Installed read-only at all times.
5. Build a complete deterministic diff.
6. Check every relevant FL instance. Unknown process state means stop.
7. Snapshot affected Effects/Generators trees and verify all hashes.
8. Stage files and validate BMP; treat FST/NFO as opaque.
9. Revalidate paths and source hashes.
10. Execute with a durable transaction journal.
11. Verify final tree and present report.
12. Preserve snapshot and provide rollback.

Stop before writing if FL is running, root changed, process state is uncertain, backup incomplete, target escapes root, files conflict, host profile unsupported or a required hash check fails.

Never use junctions/symlinks or live mutation as the default sync strategy. Never prune by default.
