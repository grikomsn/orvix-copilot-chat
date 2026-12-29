# Changelog

## 2.0.9

### Patch Changes

- e34c224: Point repository, support, and documentation links at the new `copilot-chat-userland/orvix` home. The Marketplace extension ID is unchanged.

## 2.0.8

### Patch Changes

- f47777e: Fix tool-result ordering and detect empty completions
  
  - Tool results now directly follow the assistant tool calls they answer, ahead of any user text sent in the same turn.
  - Repeated full tool names are no longer concatenated, named non-message SSE events such as metrics trailers are ignored, and empty or tool-less completions are reported as errors.
  - Request bodies no longer carry lone UTF-16 surrogates; HTTP errors show only a bounded message from structured error bodies; inline suggestions strip code fences; the picker shows cached-input prices.
  
  Shared provider plumbing now comes from the copilot-chat-kit submodule, so fixes land in every Copilot Chat provider extension at once.

## 2.0.7

### Patch Changes

- e467046: Stabilize reasoning segment identity so thinking stays in one bubble

  The chat renderer assigns fallback ids and timing to id-less thinking
  parts as they render; the next delta then reads as a different reasoning
  run and the model stops merging, splitting one reasoning stream into a
  bubble per delta ("thinking cut off"). Reporters now send a stable
  request-scoped segment id on every thinking part, keeping all deltas of
  a segment mergeable for the whole stream.

## 2.0.6

### Patch Changes

- c8142a1: Keep streamed reasoning in one thinking bubble when usage arrives mid-stream

  Copilot Chat merges a provider's thinking deltas only while the previous
  reported part is also thinking, so interleaved usage data parts split
  reasoning into one "Thought" bubble per delta and made long reasoning
  appear cut off. Usage data parts are now held back while a thinking
  segment is open and flushed when the segment closes.

## 2.0.5

### Patch Changes

- 458f020: Resync bundled Orvix managed-model metadata with the live catalog.

## 2.0.4

### Patch Changes

- 2002da5: Count tool results, tool arguments, thinking, and image inputs when budgeting Copilot Chat context, and explain how to recover from context-window errors.

## 2.0.3

### Patch Changes

- 09d0b58: Map aborted requests to a friendly "Request cancelled or timed out" message in
  shared error formatting instead of surfacing the raw AbortError text.

## 2.0.2

### Patch Changes

- d1b0a05: Resync bundled Orvix managed-model metadata with the live catalog.

## 2.0.1

### Patch Changes

- 717d385: Document Copilot SDK reasoning controls and their supported effort tiers, and add regression coverage for discovery and native request translation. Existing provider request behavior is preserved.

## 2.0.0

### Major Changes

- b7c2c76: Replace stable entry IDs with group-name native entries

  Provider entries now use only a VS Code-owned API key; the entry's group name is its label. Credentials, catalogs, usage, and billing sessions are scoped by a one-way fingerprint of the key instead of an explicit `entryId`, and model IDs are the raw hosted IDs because the host namespaces them per group.

  - Add an Orvix entry with just an API key (no Entry ID field).
  - Remove the Select/Forget/Restore entry commands and the `managementEntry`, `inlineSuggestionsEntry`, and `imageEntry` settings; management, inline suggestions, and image generation use the active (most recently provisioned) key.
  - Import the billing session for the active credential instead of a selected entry.
  - Recreate existing entries with the new single-field flow and re-import any billing session; old entry IDs are not migrated.

## 1.0.1

### Patch Changes

- 283c9bc: Add live-verified thinking profiles for GLM 5.3 Flash, DeepSeek V4.1 Flash, and MiMo

  Live probes against the Orvix API (2026-10-09) verified that these managed routes accept `reasoning_effort` and diverge from sibling providers' stricter gateways:

  - `orvix/glm-5.3-flash` accepts `none | low | high | max` (ai& rejects `none`; Orvix genuinely disables thinking with it)
  - `orvix/deepseek-v4.1-flash` accepts `none | low | high | max` (ai& rejects `low`)
  - `orvix/mimo-v2.5`, `orvix/mimo-v2.5-pro`, and `orvix/mimo-v2.6-pro` accept `none | low | high` (the routes also tolerate `default`, which is deliberately not offered since upstream treats it as "send nothing")

  All three previously had no model picker because no profile was registered; they now expose the Reasoning Effort control with `high` as the default. `:free` variants inherit the paid id's profile via the existing fallback chain.

## 1.0.0

### Major Changes

- 7587dcb: Use VS Code native provider entries exclusively, with required unique entryId values and separate explicit management, inline suggestion, and image generation selections. Keep model selections stable during key rotation while retiring stale request handles and isolating inference usage and catalog caches. Forgotten IDs stay blocked across restarts until explicitly restored; automatic model discovery cannot revive their credentials.

  Bind each imported browser billing session explicitly to its selected entry and current credential. Reject stale billing updates after session replacement, rotation, or forgetting an entry, and persist only local inference activity and minimal entry observations. Command-managed API keys and unbound billing sessions are no longer read or migrated; recreate native entries and re-import their owning billing sessions.

  Preserve incremental reasoning and text order, close thinking on every terminal path, uniquely identify missing tool calls, join parallel index/ID argument fragments, handle fragmented CRLF, and clean up cancelled or failed streams. Keep successful empty model directories authoritative and preserve raw managed orvix/\* and BYOK routing.

## 0.7.5

### Patch Changes

- 8a77d27: Mirror the live `orvix/auto` route capabilities in the bundled fallback metadata: 384,000-token output ceiling with vision, tool calling, and reasoning-effort controls

## 0.7.4

### Patch Changes

- 9f3b648: Resync bundled model metadata with the live Orvix catalog: add managed
  fallback entries for `deepseek-v4.1-flash`, `hy3`, `hy4-preview`, and
  `mimo-v2.6-pro`, and drop the retired `glm-5.3-flash:free` and
  `grok-4.7:free` routes from the bundled list (free routes still inherit
  their paid id's metadata if the routes return).

## 0.7.3

### Patch Changes

- efed46c: Prettify free-route model names: the raw `:free` suffix now renders as a
  "(Free)" suffix in the model picker, e.g. "Grok 4.7 (Free)" instead of
  "Grok 4.7 Free".

## 0.7.2

### Patch Changes

- 77a5e0d: Let a `:free` model route inherit its paid id's verified reasoning-effort profile, so a newly listed free variant keeps its reasoning picker instead of losing it.

## 0.7.1

### Patch Changes

- 1218d59: Resync the managed Orvix catalog with the live `/v1/models` response (verified 2026-09-28 with a fresh project key):

  - Add newly served managed routes: `orvix/grok-4.7` (replacing `grok-4.6`, which live no longer serves), `orvix/atria-dawn-preview`, `orvix/jev`, and the `:free` variants `deepseek-v4-flash:free`, `gemini-3.5-flash:free`, `glm-5.3-flash:free`, `gpt-5.6-luna:free`, `grok-4.3:free`, `grok-4.7:free` — with live-advertised capabilities and the `gpt-5.6-luna:free` reasoning profile.
  - Correct the offline `orvix/glm-5.3-flash` fallback to advertise vision input and tool calling, matching the live catalog.
  - Keep image-generation routes (`flux-*`, `midjourney`, `seedream-*`) out of the Copilot Chat model picker.
  - Replace the offline fallback pairing `orvix/auto` + `orvix/muse-spark-1.2` with `orvix/auto` + `orvix/gpt-5.6-terra`, since live no longer serves Muse Spark; retired ids (`muse-spark-1.2/1.3`, `grok-4.6`) remain in the enrichment map in case Orvix re-serves them.
  - Add Grok 4.7's upstream estimate ($2 in / $0.50 cached / $6 out per 1M tokens, mirroring Grok 4.6); free variants get no price estimate (never guessed).

## 0.7.0

### Minor Changes

- e361f5b: Inline generated images into chat responses. The `orvixImages` tool now
  attaches each generated image to its tool result as an image data part, so
  images render directly in the Copilot Chat thread (matching the built-in
  browser screenshot tool) instead of URL-only text. Inlining is unconditional
  and best-effort: hosted URLs are fetched with a per-image 30 s timeout and a
  10 MB cap, `b64_json` responses decode directly, and any fetch or size failure
  just skips that image — the URLs and credits text are always present.
  Vision-capable chat models receive the inlined bytes on later turns and can
  iterate on their own generated images; requests from non-vision Orvix models
  degrade tool-result images to a `[image/… data omitted]` placeholder at the
  conversion layer, so threads survive model switches to text-only models.

## 0.6.0

### Minor Changes

- ecc25f2: Enrich model metadata with best-effort per-token pricing. Orvix does not disclose per-token rates on its model endpoint, so the extension now reports pricing from live API data when a provider advertises it, otherwise falling back to the upstream provider's published USD per-1M-token rates (sourced from models.dev) for managed `orvix/*` models. BYOK models without either source show no price rather than a guessed one. Pricing surfaces in the model picker, usage tooltip, and usage quick pick. Models.dev metadata now round-trips cost through the persisted cache, and unknown managed models no longer get a fabricated price.
- ecc25f2: Add an image-generation language-model tool (`orvixImages`, contributed as `orvix-copilot-chat_generateImage`) that calls the Orvix `POST /v1/images/generations` endpoint and spends prepaid Image Credits. It supports the image catalogue models (flux-2-pro, qwen-image-3.0, gpt-image-2, grok-imagine-image, seedream-5.0-pro, midjourney, gemini-3-pro-image), returns hosted image URLs plus the credits spent, and never inlines image bytes into the model context. Image Credits are now tracked separately from USD credits: with a gateway session imported, the status bar, tooltip, and usage quick pick show the remaining Image Credits summed from active `grantsImage` plans, and live per-model credit costs come from the gateway `models/catalogue` (with a bundled fallback table when no session is available).
- ecc25f2: Harden the `orvixImages` tool and add a configurable default image model. Space out pre-stream image retries with the shared backoff policy (honoring `Retry-After`), bound tool invocations to a 120-second timeout, and return actionable error guidance for rate limits and Orvix-side 502 outages. `model` is now optional in the tool schema: omitted or unknown models fall back to the new `orvixCopilot.defaultImageModel` setting (default `flux-2-pro`), configurable via the new **Orvix: Set Default Image Model** command and the Manage Connection menu, so a calling model's bad slug guess can no longer block generation.

## 0.5.0

### Minor Changes

- 20056dc: Adds a Context Window picker control (Auto, 64K, 128K, 200K, Maximum) that caps how much conversation history each request sends, clamped to the model's registered input limit.

### Patch Changes

- 20056dc: Fix Auto context size being interpreted as zero input tokens by VS Code, collapsing the context indicator to the output reserve and triggering premature compaction.

  Reserve up to 32K response tokens by default instead of subtracting the entire output capability from the context window. Honor positive live shared-context limits independently of output capability.

- 20056dc: Report each model's `maxInputTokens` as context minus the output budget so the picker's context window matches the model's real usable input and no longer collapses to the output cap.

## 0.4.0

### Minor Changes

- 8a3778b: Add experimental, opt-in inline code suggestions (ghost text) powered by the Orvix gateway with `reasoning_effort: "none"`. Enable with `orvixCopilot.inlineSuggestions` and choose the model (`inlineSuggestionsModel`, default `orvix/deepseek-v4-pro`; the only model live-measured to honor the switch with zero hidden reasoning). A new **Orvix: Set Inline Suggestions Model** command (also in the Manage menu) lists models whose verified thinking profile includes `none`, ordered cheap-and-fast first with measured badges and warnings; a custom model id remains enterable. Debounce, timeout, token budget, and context windows are configurable. The Copilot Chat prompt box is excluded unless separately enabled, and document context is never logged.

## 0.3.4

### Patch Changes

- e13add6: Improve display-name normalization for model IDs that are not yet in the managed catalog: future `orvix/*` entries drop the redundant vendor prefix and recurring families render with vendor casing (`GPT`, `GLM`, `MiMo`, `DeepSeek`, `MiniMax`, title-cased `Qwen`/`Kimi`).
- e13add6: Resync the managed model catalog with the live Orvix directory. Adds display names and enforced limits for `orvix/glm-5.2`, `orvix/gpt-5.6-sol`, `orvix/gpt-5.6-terra`, `orvix/grok-4.6`, and `orvix/qwen-3.8-flash`, and exposes verified Reasoning Effort pickers for the new reasoning-capable models (`orvix/glm-5.2`, `orvix/gpt-5.6-sol`, `orvix/gpt-5.6-terra`).

## 0.3.3

### Patch Changes

- 28066d0: Correct managed-model context and output limits, route-specific capabilities, available reasoning-effort controls, and picker names.

## 0.3.2

### Patch Changes

- ba66922: Fix the reasoning effort picker not appearing in the Copilot model picker. The reasoning schema was spread directly onto the model info object instead of nested under `configurationSchema`, so VS Code never rendered the toggle. Reasoning-capable Orvix models now expose their per-model Reasoning Effort values.

## 0.3.1

### Patch Changes

- c6a7198: Fix credits/usage tracking on the Orvix gateway. The gateway is authenticated by a user session (the API key is inferencing-only), so add an **Orvix: Import Usage Session** command to paste the browser session token, stored in Secret Storage, and use it for billing and usage. When no session is present, the usage view degrades gracefully: it shows locally tracked request/token totals from the inference stream, hints at the **Import usage session** fix, and explains the browser sign-in requirement instead of a raw 401. Refreshing explicitly from the usage quick pick offers to import a session. Also surface the IDR account balance, active plans, and top-up history from `/balance` and `/balance/topups`.

## 0.3.0

### Minor Changes

- 38087e7: Add Orvix Credits and usage tracking: a status-bar balance (`Show Usage and Credits`), a quick-pick overview with refresh plus links to the Orvix usage and billing pages, 7-day usage summary, credit transactions, and per-request token tracking persisted across sessions.

## 0.2.1

### Patch Changes

- 4abaf73: Refactor the reasoning-effort request gating into a vscode-free helper (`src/provider/effort.ts`) so it can be covered by the colocated `node` test runner. No behavior change.

## 0.2.0

### Minor Changes

- 584481b: Add a reasoning-effort toggle for Orvix models that support it. Reasoning-capable models now expose a **Reasoning Effort** picker in the Copilot model picker, with values verified per model against the live Orvix API (e.g. `orvix/glm-5.3-flash` exposes `low`/`high`, `orvix/gpt-5.6-luna` exposes `low`/`medium`/`high`/`max`, and most other reasoning models expose `minimal`/`low`/`medium`/`high`/`max`). A new `orvixCopilot.reasoningEffort` setting (default `high`) controls the default, per-request picker selections override it, and unsupported values fall back to the model's profile default. The effort is surfaced in diagnostics and the test-inference command.

## 0.1.2

### Patch Changes

- 1574133: Align the extension icon and repository cover with the sibling provider convention: Orvix and GitHub Copilot marks side by side on black.

## 0.1.1

### Patch Changes

- 0ea5e27: Use Orvix's managed-model capability catalogue, keep unknown models conservative, group models by native family, and retry documented pre-stream rate limits.

## 0.1.0

### Minor Changes

- 9a7e742: Launch the Orvix provider for GitHub Copilot Chat with managed and BYOK model discovery, streaming responses, image input, agent tools, and secure multi-key configuration.
