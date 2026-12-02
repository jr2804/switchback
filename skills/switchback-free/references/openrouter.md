# openrouter.ai

## Check active

```bash
# List every configured provider's models (the CLI takes no provider flag)
opencode models | grep '^openrouter/'
```

If this returns lines, openrouter is active. If it errors or returns nothing,
skip this provider.

## Query model list

```bash
opencode models | grep '^openrouter/'
```

(As of opencode CLI v2.1.3 there is no `--provider` or `--limit` flag.)

Or via the REST endpoint (requires `OPENROUTER_API_KEY`):

```powershell
Invoke-RestMethod -Uri "https://openrouter.ai/api/v1/models" `
  -Headers @{ Authorization = "Bearer $env:OPENROUTER_API_KEY" } |
  Select-Object -ExpandProperty data |
  Select-Object id, name, @{N='free'; E={ $_.id -match '(:free|-free)$' }}
```

## Free-model detection

OpenRouter free models follow the `:free` suffix convention:

- `meta-llama/llama-3.1-8b-instruct:free`
- `google/gemini-2.0-flash-exp:free`
- `qwen/qwen-2.5-7b-instruct:free`
- `mistralai/mistral-7b-instruct:free`

### Special cases (no suffix, always free)

None today. (`big-pickle` used to be listed here; as of 2026-10-23 it appears
under the `opencode` provider — see `references/opencode-ai.md`.)

### Chat-shape filter — exclude helper endpoints

A `:free` id is not automatically a chat model. OpenRouter's
`GET /api/v1/models` record declares each model's capability surface, so the
check happens at query time, before any inference request (never from error
text):

- `supported_parameters` — a real chat model lists sampling parameters
  (`temperature`, usually `top_p`/`top_k`, `max_tokens`). Helper endpoints list
  only their narrow contract:
  - `scaledown/toolcall:free` → only `tool_choice, tools`
  - `scaledown/summarize` / `scaledown/extract` → only `max_tokens`
  Require at least one of `temperature`, `top_p`, `top_k`; drop the rest.
- `architecture.tokenizer: "Router"` — marks alias routers, not models.

### `openrouter/free` — excluded by default

`openrouter/free` ("Free Models Router") is OpenRouter's random free-model
router: it has no `:free`/`-free` suffix, selects a backend at random (so the
served model is invisible), and is frequently busy. Leave it out of the chain.
The user may add it by hand when they explicitly want the router.

## Verification

Confirm each candidate model appears in the model-list response. If a
hardcoded name (like `big-pickle`) is missing from the list, mark it stale and
recommend filing an issue at <https://github.com/openrouter/openrouter/issues>.
