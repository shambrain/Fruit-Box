# AI assistance boundary and design

## Purpose

AI should help a producer find, understand and organize tools. It must not become a plugin host, mutate the DAW project, manipulate the native database autonomously or become a startup/network dependency.

The core FruitBox experience must be useful without an AI model installed.

## High-value user experiences

### Semantic plugin search

A user can describe intent instead of remembering product names:
- "soft saturation for a vocal bus"
- "a clean transparent limiter"
- "a granular instrument for textures"
- "something like the compressor I used in my last project"

The assistant translates the request into a constrained search intent (roles, tags, format, instrument/effect, vendor preference and optional wording). The deterministic Catalog/Search service returns the real installed results. The model must never invent an installed plugin or claim that a plugin is available when the catalog does not contain it.

### Intelligent tagging

Suggest role, category, workflow use and descriptive tags from plugin name, vendor, verified identifiers and user-provided notes. Present evidence and confidence. User accepts, edits or rejects each suggestion.

### Plugin explainer and comparison

Compare two catalog entries using verified vendor/format/type metadata and the user's own notes. Clearly distinguish facts known from the catalog from inferred or missing information. Do not assert detailed sonic behavior based only on a product name.

### Smart collection assistant

Convert plain language into a deterministic, schema-validated collection filter. Display the filter in human-readable form and preview every affected plugin before saving. The result is a normal FruitBox collection rule, not generated code.

### Creative chain ideas

Suggest a possible sequence of effect roles or installed plugins, with a short reason for each stage and uncertainty where metadata is incomplete. Keep the result as a visual recipe/card first. The user decides what to open or insert using FL Studio's own controls. Do not claim the order is ideal for every source or automatically route plugins.

### Compatibility helper

Summarize recorded per-plugin compatibility notes, the exact tested FL/OS profile and the official wrapper controls relevant to a report. Community reports must be labeled as individual reports rather than confirmed universal defects.

## AI provider architecture

Define a provider-neutral boundary in Application:

- IAiCapabilityProvider — returns supported capabilities, availability and resource hints.
- ITextGenerationProvider — produces typed structured suggestion payloads.
- IEmbeddingProvider — optional local embeddings for semantic retrieval.
- IAiModelRegistry — records model/provider ID, version, model license metadata and user-selected configuration.
- AiPolicyService — enforces allowed input fields, output schemas, privacy policy and user consent.
- SuggestionReviewService — validates and presents suggestions; only explicit user approval can call normal catalog operations.

No UI view model should call a model SDK directly. The AI provider cannot reference filesystem write services, sync executors, host keystroke adapters or plugin-loading services.

### Supported provider strategy

Do not lock the product to a specific model family or weight file.

1. **No provider (default):** deterministic metadata rules and SQLite search work without AI.
2. **Ollama local adapter (optional):** connect only to a user-selected local endpoint. The current Ollama API supports JSON-schema structured outputs and embeddings. Validate and parse all output before use. Never assume the default localhost port is safe if the user has configured a custom endpoint.
3. **ONNX Runtime GenAI adapter (optional):** native .NET inference for compatible ONNX-exported models. Model architecture, tokenizer, runtime package and execution provider must be a tested compatible set. Do not promise GPU support merely because the system has a GPU.
4. **Remote/cloud provider:** not in the initial implementation. A future connector would require an explicit per-provider opt-in, clear data disclosure, no path disclosure by default and a separate security review.

References:
- https://docs.ollama.com/capabilities/structured-outputs
- https://docs.ollama.com/api
- https://onnxruntime.ai/docs/genai/
- https://learn.microsoft.com/en-us/windows/ai/models/get-started-models-genai

### AMD/Windows deployment note

Ollama's current GPU-support documentation lists a specific subset of AMD Radeon cards for Windows ROCm/HIP. It also documents Vulkan as an additional path for more Windows/Linux GPU vendors. Therefore GPU acceleration is a capability probe, not a required installation condition. The app must test the configured provider, show whether inference is using GPU or CPU when that information is available, and provide a CPU/AI-disabled fallback. Never install drivers or change GPU settings automatically.

Reference:
- https://docs.ollama.com/gpu
- https://docs.ollama.com/windows

## Structured request/response safety

The model receives only the smallest user-approved context needed for a task. Example input may include catalog item IDs, display names, vendor and existing user tags; it must not include full filesystem paths, license keys, project contents or plugin binary data by default.

Every response uses a bounded schema:
- task type enum;
- plugin IDs selected only from the candidate IDs supplied by the app;
- known metadata fields;
- proposed tags/roles drawn from user-editable taxonomy or marked as new suggestions;
- confidence and short rationale;
- optional deterministic search query/filter fields.

Validation requirements:
- reject unknown fields, IDs not in the candidate set, invalid tags, malformed JSON and excessive response sizes;
- enforce string/array length and candidate-count limits;
- never execute model-produced code, shell commands, SQL, filesystem paths or arbitrary tool calls;
- never let the model write to the native database or execute a registered command;
- cap timeout, tokens, concurrent requests and retained conversation context;
- treat retrieved descriptions and model responses as untrusted data.

The model may propose a FruitBox catalog change, but the user reviews it and the normal validated catalog service applies it. A proposal can never bypass business rules or synchronization gates.

## Data protection

- Local-only is the default.
- Do not upload the user's plugin inventory, library paths, machine identifiers, license details or project metadata.
- The user must explicitly choose a model and provider.
- Show the model name, source, version/quantization when known, disk footprint and license information before downloading/importing.
- Never bundle a large model with the base app installer.
- Model downloads are explicit, resumable, size/hash checked and removable from Settings.
- Never download or run arbitrary user-supplied model code.
- Avoid retaining full prompts/responses unless the user enables a local diagnostics option.

## Roadmap

- **MVP:** deterministic plugin roles, user-editable synonyms, classic text search, FTS. No model required.
- **Later:** optional local AI tag suggestions and structured natural-language query parsing.
- **Later:** optional embeddings with deterministic lexical fallback and measurable relevance tests.
- **Later:** chain/collection idea cards grounded in installed catalog items.
- **Not planned:** autonomous DAW actions, automatic plugin insertion/routing, cloud training on user catalog, plugin-binary analysis or model-generated preset parameter writes.

## Tests

- Fake provider for deterministic application tests.
- Missing provider and unavailable endpoint.
- Invalid JSON, schema violation, unknown plugin IDs and prompt injection in plugin descriptions.
- Very large catalog/response and timeout/cancellation.
- User rejects a suggestion and no catalog state changes.
- User approves a suggestion; only intended tags/aliases/collection rules change.
- Verify all core search/organize flows pass with all AI packages absent.
- Verify no AI task can reach filesystem sync, host automation or project mutation interfaces.
