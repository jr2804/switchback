---
name: switchback-free
description: >-
  Add or update a virtual model (default: sb-free) in switchback whose fallback
  list contains only free models from openrouter.ai, opencode.ai, and
  nousresearch.com. Use when the user asks to add/update a free-model virtual
  model, refresh sb-free, or remove stale hardcoded free-model names. Each
  provider has its own reference file in references/.
---

# switchback-free

Add or update a `sb-free` virtual model in `switchback.yaml` whose fallback
list contains only verified free models.

## Workflow

1. **Check active providers** — Determine which providers are configured in
   the user's pi/opencode setup. Only query providers that are actually active.
   See each provider's reference file for how to check.

2. **Query model lists** — For each active provider, fetch its model list using
   the method documented in its reference file.

3. **Identify free models** — A model is considered free if:
   - Its name ends with `:free` or `-free` (e.g. `meta-llama/llama-3.1-8b-instruct:free`,
     `google/gemini-2.0-flash-exp:free`), **or**
   - It appears in the provider's known-free-names list (e.g. `big-pickle` on
     opencode.ai, `opencode/big-pickle` — no suffix but always free).

   Always prefer live model-list data over hardcoded names. The hardcoded lists
   in the reference files are fallbacks for special cases that don't follow the
   suffix convention.

   **Chat-shape filter (metadata, not error text).** A free id can name a
   non-chat helper endpoint. OpenRouter's `/api/v1/models` record answers this
   before any request: a real chat model declares sampling parameters
   (`temperature`, usually `top_p`/`top_k`) in `supported_parameters`, while a
   helper declares only its narrow contract — `scaledown/toolcall:free` lists
   just `tool_choice, tools`, and `scaledown/summarize` / `scaledown/extract`
   list only `max_tokens`. Require at least one of `temperature`, `top_p`,
   `top_k` and drop candidates that fail; `architecture.tokenizer: "Router"`
   also marks alias routers. `opencode models` prints ids only, so the suffix
   rule stays the sole signal for opencode.ai.

   **Excluded by default:** `openrouter/free` (the "Free Models Router"). It is
   a router alias, not a concrete model: it hides which model served the request
   and is frequently busy. Leave it out; the user may add it by hand if they
   explicitly want it.

4. **Verify models** — For each candidate free model, confirm it appears in the
   provider's model list response. We check the model-list endpoint rather than
   making a full API call because a real API call conflates too many failure
   modes (invalid/deprecated model, connection failure, auth error, quota
   exceeded) — a model-list hit is a reliable signal that the model exists and
   is reachable at query time. This means a model can pass verification but
   still fail at inference time if it's since been removed or is temporarily
   down; that's acceptable because the fallback list is re-queried on every run.

5. **Clean stale names** — Compare the current `sb-free` fallback list against
   the verified live list. Any hardcoded name that no longer appears in the
   provider's model list is stale: remove it and recommend the user file an
   issue at the provider or upstream. A model that still resolves but has
   become unreliable or poor quality is a different case: keep it in the list
   and suggest the user disable it by hand (`/switchback-disable
   <provider/model>` in pi or the OpenCode plugin), which persists in
   `disabled.json` and survives this skill rewriting the fallback list.

6. **Write config** — Update `switchback.yaml` with the `sb-free` virtual
   model containing the verified free-model fallback list, sorted
   deterministically (alphabetical by provider, then by model name).

   There is exactly **one shared base** config file:
   `~/.config/switchback/switchback.yaml` (relocate the whole directory with
   the `SWITCHBACK_CONFIG_DIR` environment variable), plus an optional per-host
   overlay beside it (`switchback.pi.yaml`, `switchback.oc.yaml`) merged over
   the base at load time. pi copies such as
   `~/.pi/agent/switchback.yaml` or `<cwd>/.pi/switchback.yaml` are ignored —
   never write to them; if such a leftover exists, move its entries into the
   shared file. The file must parse and validate on save — the loader throws
   on a broken edit, and a repeated `id:` inside `models:` keeps only the
   first entry and warns.

   Bare ids are canonical: `id: auto` normalises to `switchback/auto`, so the
   `switchback/` prefix is optional and redundant. Write the bare form (as
   `switchback.yaml.example` does); keep an existing prefixed id as-is rather
   than rewriting it unless the user asks.

   **Host-only free models.** `opencode/*` (opencode-zen) free models work only
   inside OpenCode — pi and plain HTTP clients get `403 FreeTierError` — while
   `opencode-go/*` and `openrouter/*` work in both hosts. Default: keep the zen
   entries in the shared chain (OpenCode is the chain's primary host; pi
   classifies and cycles past them, spending a blocked hop on each). If the
   user wants pi to stop paying those hops, split with the OpenCode overlay:
   the base chain carries only host-neutral entries and `switchback.oc.yaml`
   holds a same-id `auto-free` with the full list. An overlay **replaces** a
   same-id chain wholesale (`mergeFileConfigs` cannot append fallbacks), so the
   overlay repeats the shared entries — keep both sides in sync when
   regenerating. If `switchback.oc.yaml` already carries an `auto-free` entry,
   the split is already in place: update **both** files, never just the base.
   Do the split only when asked; the single base is the default.

   A chain names its classifier by address in `decisionModel:` (for example
   `decisionModel: typesafe/jev-latest` or `decisionModel: ollama/tev1:0.8b`);
   connection details, when not resolved from the classifier catalog, live in
   the top-level `decisionModels:` map keyed by that same address. There is no
   `jev:` block. See `docs/configuration.md` → Decision model.

## Adding a new provider

1. Create `references/<provider-name>.md` with:
   - How to check if the provider is active in pi/opencode
   - How to query its model list (endpoint or CLI command)
   - Known free-model suffixes or special-case names
2. Add a row to the provider table in this file (SKILL.md).
3. Update the workflow step 1 to reference the new provider.

## Provider reference files

| Provider                    | Reference file                          |
| --------------------------- | --------------------------------------- |
| openrouter.ai               | `references/openrouter.md`              |
| opencode.ai (opencode, opencode-go) | `references/opencode-ai.md`     |
| nousresearch.com            | `references/nousresearch.md`            |

## Verification approach — why model-list only

We verify free models by checking that the provider's model-list endpoint
returns the model successfully, rather than making a full inference API call.
A full API call would conflate invalid/deprecated models, connection failures,
authentication errors, and quota exhaustion — all of which return different error
codes that would require brittle error-classification logic. A model-list hit
is a reliable signal that the model existed and was reachable at query time.
The trade-off is that a model can pass verification but fail at inference time
if it's been removed or is temporarily down between runs; this is acceptable
because the fallback list is re-queried every time the skill runs, so stale
entries are cleaned up on the next invocation.
