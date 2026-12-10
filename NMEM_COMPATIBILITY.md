# Nowledge Mem compatibility branch

Based on upstream Rig v0.42.0. This branch carries only the compatibility work
still required by Nowledge Mem after upgrading from its v0.38.2 fork.

| Contract | Remaining patch |
| --- | --- |
| Headless ChatGPT OAuth cannot wait indefinitely | Injectable OAuth HTTP client; bounded defaults; token-safe deadline errors |
| OpenAI-compatible system prompts | Serialize system content as a plain string |
| Provider cache accounting | Preserve `prompt_tokens_details.cache_write_tokens` in normalized usage |
| Gemini through OpenAI-compatible relays | Preserve each call's provider extensions and thought signature across normalization, streaming, and history replay |
| Strict tool object schemas | Normalize snake-case additional properties and close every object schema |
| Responses gateway capabilities | Consume existing caller controls for instruction placement and omitted temperature/output limits, using the upstream instruction placement policy |
| Responses JSON mode without a schema | Accept `text.format {type: json_object}` in requests and echoed responses (nowledge-co/mem#8158) |
| ChatGPT subscription structured output | Keep a caller `text.format {type: json_schema}` on the Codex backend (the shape the Codex CLI sends); still drop every other text control (https://github.com/nowledge-co/mem/issues/10509) |
| Delta-less Responses output | Recover unseen text/refusal parts from done/completed frames without duplicating streamed parts |
| Copilot Responses-only models | Route completions by the model's declared `supported_endpoints` (cached `GET /models`), retry once on the other endpoint after `unsupported_api_for_model`, share the catalog across clients (nowledge-co/mem#9880) |
| Mem Bazel source contract tests | Export the OAuth sources through a small Bazel package |
| Background skill proposals | Report malformed completed tool arguments as a typed error. Opted-in callers can reissue the model turn once after accounting for its terminal usage. The rejected response runs no tools. |
| Mem search dependency alignment | Pin the optional LanceDB adapter to 0.33.0 / Lance 9, matching the App search projection; retain Arrow 58 |

Upstream now covers noninteractive authentication, Anthropic string tool-input
coercion, reasoning aliases, id-less assistant input, completed tool identity
assembly, and ChatGPT empty terminal output. Their old patches are not replayed.

Rig 0.42 separates the `rig` facade, `rig-core`, and `rig-agent`. Consumers must
use the facade for agents, migrate hooks/dynamic tools, and preserve old durable
message formats at their own persistence boundary. App and Cloud must pin this
same commit. See nowledge-co/mem#3473 for consumer integration and validation.

The OpenAI-compatible replay cassettes deliberately update only system request
content from text arrays to the string form emitted by this compatibility
branch. Recorded responses remain unchanged; these request edits are not new
live-provider recordings.
