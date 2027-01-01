---
name: plugin-inventory-reconciliation
description: Import FL plugin inventory, resolve variants and reconcile changes without losing user organization.
---

# Plugin inventory reconciliation

- Read FL Installed, Effects and Generators trees without changing them.
- Preserve original relative paths and file hashes.
- Create logical plugin and concrete variant records separately.
- Prefer stable identifiers and verified vendor metadata.
- Keep weak matches as duplicate candidates, not silent merges.
- Maintain separate FL scan, classification, favorite and FruitBox collection states.
- Compare each import with the previous snapshot.
- Never delete an entry merely because a fast scan omitted it.
- Surface new, missing, changed, ambiguous and unverified items for review.
- Keep user tags, aliases, collections and notes stable when inventory refreshes.
