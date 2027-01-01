---
name: local-ai-tagging
description: Add optional explainable plugin-role and tag suggestions without weakening local-first behavior.
---

# Local AI tagging and discovery

- Core catalog and search must work fully offline with no AI package installed.
- Use deterministic rules first and retain the reason for every suggestion.
- Use only plugin names, vendor names, user notes and metadata the user chooses to include.
- Do not execute, decompile or inspect third-party plugin binaries.
- Never auto-apply a tag, merge identities or modify FL files.
- Never upload plugin inventory or filesystem paths to a remote model by default.
- A local model is optional and must be user-installed or explicitly approved for download.
- Keep provider interfaces independent of Ollama, ONNX Runtime GenAI or any one model family.
- Validate model outputs against strict schemas and the set of candidate plugin IDs supplied by the app.
- Never execute generated code, SQL, shell commands, arbitrary tools or filesystem paths.
- Do not connect AI to SyncExecutor, host keyboard adapters, plugin loading or project mutation.
- Present confidence, evidence and accept/reject/edit actions.
- User edits always override suggestions.
- Test malformed output, prompt-injection-like catalog descriptions, timeouts and absent providers.
