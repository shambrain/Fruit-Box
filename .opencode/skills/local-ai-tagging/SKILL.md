---
name: local-ai-tagging
description: Add optional explainable plugin-role and tag suggestions without weakening local-first behavior.
---

# Local AI tagging and discovery

- Core catalog and search must work fully offline.
- Use deterministic rules first and retain the reason for every suggestion.
- Use only plugin names, vendor names, user notes and metadata the user chooses to include.
- Do not execute, decompile or inspect third-party plugin binaries.
- Never auto-apply a tag, merge identities or modify FL files.
- Never upload plugin inventory or filesystem paths to a remote model by default.
- A local model is optional and must be user-installed or explicitly approved for download.
- Present confidence, evidence and accept/reject/edit actions.
- User edits always override suggestions.
- Test ambiguous product names and misleading vendor strings.
