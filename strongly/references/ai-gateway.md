# AI Gateway

The Strongly **AI Gateway** puts every model behind one endpoint. You register
models (both **third-party** provider models like OpenAI, Anthropic or Amazon Bedrock, and
**self-hosted** models the platform deploys for you), store the provider
keys, and then call any of them with the same request shape. The gateway adds
guardrails, semantic caching, and usage analytics (requests and tokens) on top.

Read this when the task is: listing or registering models, storing/testing a
provider API key, calling a model (chat, completions, embeddings, audio, image/
video/music, moderation, rerank, decisions, tokenize), deploying and waking a self-hosted
model, or reading guardrail and analytics data.

**Auth** follows `SKILL.md`. Outside Strongly send `-H "X-API-Key:
$STRONGLY_API_KEY"` to `$HOST/api/v1`; inside Strongly the bearer is
auto-injected against `$STRONGLY_API_URL/api/v1`. Below, `$BASE` is whichever
applies, and `auth=(-H "X-API-Key: $STRONGLY_API_KEY")` outside Strongly.

**Scopes.** Reads need `ai-gateway:read`, writes need `ai-gateway:write`, model
calls need `ai-gateway:inference`, and guardrail routes need `guardrails:read` /
`guardrails:write`. A missing scope returns `403 scope-required`; add the scope,
do not work around it.

**See also.** To train or fine-tune a model, see `references/mlops.md`. A/B
tests, drift and prediction records are for model registry models, not these
gateway models: `references/ab-testing.md`, `references/drift.md`.

---

## 1. Models: list what the user actually has, first

Do not assume a model or hardcode a model name. **List the user's configured
models** and pick a real `_id`. Every inference call in section 4 takes a model
`_id` (or its `vendorModelId`), so this is always the first step.

```bash
# What is configured, and the third-party vs self-hosted split
curl -s "${auth[@]}" "$BASE/ai-gateway/models/overview" | jq '.data'
#   { total, active, deploying, stopped, failed, thirdParty, selfHosted }

# List models (paginated). Filter and search to narrow.
curl -s "${auth[@]}" "$BASE/ai-gateway/models?type=third-party&status=active" | jq '.data[] | {_id,name,provider,type,status,modelType}'
curl -s "${auth[@]}" "$BASE/ai-gateway/models?type=self-hosted"               | jq '.data[] | {_id,name,status,deploymentConfig}'
curl -s "${auth[@]}" "$BASE/ai-gateway/models?q=embed&modelType=embedding" | jq '.data'
curl -s "${auth[@]}" "$BASE/ai-gateway/models?modelType=chat,multimodal,completion" | jq '.data'   # the models an agent can run on
```

- `type` is `third-party` or `self-hosted`. That is the load-bearing
  distinction: a **third-party** model calls out to a provider (needs a provider
  key, section 2) and activates instantly; a **self-hosted** model runs as a pod
  the platform builds and may need a spin-up before it answers (section 3).
- `status` is one of `active`, `deploying`, `stopped`, `failed`, `inactive`.
- The list omits build/deploy logs and the Dockerfile; `GET /ai-gateway/models/:id`
  returns the full detail document.
- A `custom` speech model (`text_to_speech` / `speech_to_text`) is any
  OpenAI-compatible speech server: the gateway calls `/v1/audio/speech`,
  `/v1/audio/transcriptions`, `/v1/audio/translations` on `endpoint.url`, sending the
  model's `apiKey` (`Authorization: Bearer`, or `parameters.auth_header_name` /
  `auth_prefix`) and `endpoint.headers` on every call. `GET /ai-gateway/models/:id/options`
  lists its voices (`{id, name, ...}`) from the server's `/v1/options`, else its
  `/v1/audio/voices`; pass a voice `id` as `voice`.

**Discovery of what you can add** (drive pickers from these, never a hardcoded
vendor or model list):

```bash
curl -s "${auth[@]}" "$BASE/ai-gateway/models/providers"            | jq '.data'   # distinct third-party providers + counts
curl -s "${auth[@]}" "$BASE/ai-gateway/models/certified?provider=openai" | jq '.data' # curated third-party catalog
curl -s "${auth[@]}" "$BASE/ai-gateway/models/prebuilt?category=llm" | jq '.data'   # self-hosted prebuilt templates, each with its certifiedEnvironment
```

**Register a model.** `name`, `type`, `provider`, and `vendorModelId` are
required. A self-hosted model is stored with its settings resolved and is not
deployed by the create: from a prebuilt template (`vendorModelId` names one) it
takes every setting from the template, and each setting sent (`instanceType`,
`resources` {cpu, memory, gpu, disk}, `dockerfile`, `port`, `envVars`,
`maxOutputTokens`, `schedulingMode`, `autoShutdownMinutes`, `scheduleRules`,
`replicas`, `scalingMode`, `minReplicas`, `maxReplicas`, `targetConcurrency`,
`useSpot`, `spotFallback`) is an override for that one model; a custom model
(no template) sends `instanceType`, `resources.disk`, `dockerfile` and `port`
(400 naming any left out). Spot is off unless `useSpot` is true. Deploy body
fields are the same model's overrides, stored before it deploys. `modelType` (chat, multimodal, embedding, ...) comes from the
certified catalog or a prebuilt template; for a model neither records, send
it, or the create is refused. A chat model records `contextWindow` and
`maxOutputTokens` the same way. A self-hosted vLLM model records the context
window its Dockerfile serves (`--max-model-len`) and a quarter of it as
`maxOutputTokens`, leaving room for the prompt (Mistral 7B: 32768 and 8192);
its owner may raise `maxOutputTokens` with `PATCH /ai-gateway/models/:id` up to
the whole context window. A third-party model may be set up to its certified cap.
An **embedding** model records `contextWindow` too (the most tokens of one input it
embeds, a whole number of at least 1) and no `maxOutputTokens`: a custom-endpoint
embedding model must state it on create (`{ ..., "modelType": "embedding",
"contextWindow": 8192 }`) and may change it with `PATCH /ai-gateway/models/:id`; a
self-hosted one takes its own from the deployed model. A knowledge base refuses an
embedding model that has none. A saved provider key is given by `apiKeyId`
only when you may use that key (yours, or one shared with you); a
key you may not use is refused as not found. `cache_config` optionally
enables the response, semantic and prompt caches (prompt caching on any chat
or multimodal model certified for it).
`promptStorage` (optional, default `stored`; change it later with `PATCH`,
the next call follows it): `stored` keeps each call's prompt and response;
`encrypted` stores them encrypted with the key of the person who made the
call, so only that person can read them back (usage, cost, latency and errors
stay readable); `none` keeps only usage, no prompt or response. Any other
value is refused (`promptStorage: must be one of stored, encrypted, none`).
`GET` always returns it. An app with sensitive data keeps its own sessions and
history.
`webSearch` (chat models; `{ mode, approvedSites }`, change it later with
`PATCH`, the next call follows it) says how the model searches the web when a
request sends `web_search_options`: `off` never (the request is answered without
a search), `native` with its vendor's own search, `strongly` with Strongly's,
which needs a model that can call tools. Left out at create it is `native` where
the vendor has a search, else `strongly`. `approvedSites` (up to 100 bare
domains, each with its subdomains; empty for any site) are the only sites it may
search. A setting the model cannot have is refused, naming the one to choose.

```bash
curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' "$BASE/ai-gateway/models" \
  -d '{"name":"GPT-6.1 Sol","type":"third-party","provider":"openai","vendorModelId":"gpt-6.1-sol",
       "cache_config":{"semantic_cache_enabled":true,"semantic_cache_threshold":0.9,"semantic_cache_ttl":3600}}' \
  | jq '.data'
```

**Amazon Bedrock** (`provider: "bedrock"`) serves models from many makers
(Anthropic, Amazon, OpenAI, Mistral, Qwen, DeepSeek, Cohere, ...). Its key is
an **Amazon Bedrock API key** (created in the AWS console under Amazon Bedrock,
API keys), stored like any other provider key (section 2); it is bound to no
Region. A Bedrock model is called in one **AWS Region**, set on the model:
`region` is required on create for a Bedrock model and refused for any other
provider, and it must be one of the Regions the certified model is served in.
Only certified Bedrock models can be added; `vendorModelId` is the certified id
(e.g. `amazon.nova-2-lite-v1:0`), never a Region-prefixed inference profile id.
`GET /ai-gateway/models/certified?provider=bedrock` gives each model's `maker`
and `regions` (both `null` for other providers); pick `region` from that list.
`PATCH /ai-gateway/models/:id` with `region` moves the model to another of its
Regions; a new `vendorModelId` without one keeps the model's Region, which the
new model must also be served in. Bedrock serves chat and embedding models; it
does not serve image generation, rerank, Amazon Nova Sonic (speech) or Nova
Reel (video) yet.

```bash
curl -s "${auth[@]}" "$BASE/ai-gateway/models/certified?provider=bedrock" | jq '.data[] | {modelId, maker, regions}'
curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' "$BASE/ai-gateway/models" \
  -d '{"name":"Claude on Bedrock","type":"third-party","provider":"bedrock",
       "vendorModelId":"<modelId from certified>","region":"us-east-1","apiKeyId":"'"$KEY_ID"'"}' \
  | jq '.data'
```

| Method / path | Does | Scope |
|---|---|---|
| `GET /ai-gateway/models/overview` | Counts: `total`, `active`/`deploying`/`stopped`/`failed`, `thirdParty`/`selfHosted`, and `byStatus`, `byType`, `byProvider` rows (`{ <field>, total }`, most first) | `ai-gateway:read` |
| `GET /ai-gateway/models` | List (`q`, `type`, `status`, `provider`, `modelType`, `limit`, `cursor`, `sort`) | `ai-gateway:read` |
| `GET /ai-gateway/models/providers` | Distinct third-party providers + counts | `ai-gateway:read` |
| `GET /ai-gateway/models/certified` | Curated third-party catalog (`provider`, `modelType`, `capability`); a Bedrock model also has `maker` and `regions` (the AWS Regions it is served in) | `ai-gateway:read` |
| `GET /ai-gateway/models/prebuilt` | Self-hosted prebuilt templates (`category`, `provider`), each with its `certifiedEnvironment` (`modelType`, `engine`, `port`, `instanceType`, `resources`, a chat model's `contextWindow`, `maxOutputTokens` (the default a model created from it records: a quarter of the context window for vLLM), `maxOutputCeiling` (the most it may be set to: the whole context window for vLLM), `limitsSource`): a deploy records these, never enter them | `ai-gateway:read` |
| `POST /ai-gateway/models` | Create (`name`, `type`, `provider`, `vendorModelId`, `modelType`, `region` (Bedrock only, required there), `contextWindow`, `maxOutputTokens`, `apiKey` or `apiKeyId`, `cache_config`, `promptStorage`, `webSearch`) | `ai-gateway:write` |
| `GET /ai-gateway/models/:id` | Full model detail; a chat model's `maxOutputCeiling` is the most `maxOutputTokens` may be set to (a vLLM model's context window, a third-party model's certified cap; `null` when nothing records one) | `ai-gateway:read` |
| `GET /ai-gateway/models/:id/options` | Model options (voices, languages, ...) | `ai-gateway:read` |
| `PATCH /ai-gateway/models/:id` | Update name/description/parameters/`cache_config`, and a chat model's `maxOutputTokens` up to its `maxOutputCeiling` (the model page's Settings tab sets the same); a Bedrock model's `region` | `ai-gateway:write` |
| `DELETE /ai-gateway/models/:id/cache` | Clear the model's cached responses (response cache and semantic cache) | `ai-gateway:write` |
| `DELETE /ai-gateway/models/:id` | Delete the model (409 while anything uses it). A self-hosted model's build and deployment go with it; its image stays, so the same Dockerfile is not built twice. Deleting one that is still building or deploying cancels it: the build stops and nothing is deployed | `ai-gateway:write` |
| `GET /ai-gateway/models/:id/metrics` | Usage/latency metrics | `ai-gateway:read` |
| `GET /ai-gateway/models/:id/time-series` | Requests, errors, tokens and mean latency over time, those you may count; `window` `24h` (hourly points) or `7d`/`30d` (daily UTC points, the default `30d`); answers `{window, granularity, start, end, points[{timestamp, …}]}`, every bucket a point, a quiet one zero | `ai-gateway:read` |
| `GET /ai-gateway/models/:id/permissions` · `PUT .../permissions` | Read / set `isShared`, `sharedWith` | read / write |

---

## 2. Provider keys (third-party models)

A third-party model needs a provider API key on file. The key value is sent
**only** on the create call and is never returned by any read route (list and
get expose name, provider, status, and test metadata, never the secret). Do not
put the key in a URL or log it.

```bash
# Store a key (name, provider, apiKey required; description optional)
KEY_ID=$(curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' "$BASE/ai-gateway/provider-keys" \
  -d '{"name":"OpenAI prod","provider":"openai","apiKey":"'"$OPENAI_KEY"'","description":"team key"}' \
  | jq -r '.data._id')

# Verify it actually works (calls the provider; records lastTestedAt + testResult)
curl -s -X POST "${auth[@]}" "$BASE/ai-gateway/provider-keys/$KEY_ID/test" | jq '.data'

# List / inspect (never returns the key value)
curl -s "${auth[@]}" "$BASE/ai-gateway/provider-keys?provider=openai&status=active" | jq '.data'
```

| Method / path | Does | Scope |
|---|---|---|
| `GET /ai-gateway/provider-keys` | List (`q`, `provider`, `status`, paging) | `ai-gateway:read` |
| `POST /ai-gateway/provider-keys` | Create (`name`, `provider`, `apiKey`, `description`) | `ai-gateway:write` |
| `GET /ai-gateway/provider-keys/:id` | Get one (no secret) | `ai-gateway:read` |
| `PATCH /ai-gateway/provider-keys/:id` | Update | `ai-gateway:write` |
| `DELETE /ai-gateway/provider-keys/:id` | Delete | `ai-gateway:write` |
| `POST /ai-gateway/provider-keys/:id/test` | Test the stored key: the gateway lists the provider's models with it (no model is called). A Bedrock key sends `{"region": "us-east-1"}` (required for Bedrock, refused for any other provider): the Region to test it in | `ai-gateway:read` |

---

## 3. Self-hosted models: deploy, spin-up, status

A self-hosted model runs on its own compute. It is an async resource: `deploy`
returns immediately and the pod finishes later, and a model can be **stopped or
scaled to zero**, so **poll status before you rely on it** (Golden Rule 3).

```bash
# Deploy (build image + run pod). Instance type comes from the body or the
# model/template's recommendedInstance; there is no silent default.
curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' "$BASE/ai-gateway/models/$ID/deploy" \
  -d '{"instanceType":"g5.xlarge","gpu":1,"replicas":1}' | jq '.data.status'

# Poll until it is serving. For self-hosted this queries the live deployment.
curl -s "${auth[@]}" "$BASE/ai-gateway/models/$ID/status" | jq '.data'   # -> status: deploying -> active
```

**Always-on, on-demand or scheduled** (chosen at create or deploy, changed
later with `PATCH /ai-gateway/models/:id` `schedulingMode`):

- **Always-on** (default): replicas stay up, no cold start, runs 24/7. For
  steady or latency-sensitive traffic. Add `autoscaling`
  (`{ enabled, minReplicas, maxReplicas, cpuThreshold }`) for variable load.
- **On-demand**: set `autoShutdownMinutes` > 0. The pod scales to zero after
  that idle window and **wakes on the next inference call with a cold start**.
  Best for bursty or occasional use (for example a model only called inside
  workflow runs). `autoShutdownMinutes` and `autoscaling` are mutually
  exclusive.
- **Scheduled**: `scheduleRules`, each `{ id, action: "start" | "stop",
  dayOfWeek: [0-6] (0 = Sunday), time: "HH:MM", timezone }` (IANA), with at
  least one start and one stop; the model runs only inside those windows. Not
  combinable with `autoShutdownMinutes`.

For an on-demand model that has scaled to zero, either let the first inference
call wake it (that call pays the cold start) or `POST /ai-gateway/models/:id/start` and
poll `/status` until `running` first. The status says when it will not come up: `waiting`
(`detail` names the machine) while the cloud has none of its machine type free, and
`wakeFailure` once the start was given up after 20 minutes (the model is `idle` again and
nothing is starting). Tell the user, wait, or use another model; do not poll on in silence.
A call waiting on that start fails with `503` `model_capacity_unavailable` and the reason. Third-party models have no pod: `deploy`/
`start` just activate them and `status` comes from the database.

| Method / path | Does | Scope |
|---|---|---|
| `POST /ai-gateway/models/:id/deploy` | Deploy self-hosted (build+run) or activate third-party. Body: `instanceType` (required for a custom model with no catalog entry; its GPU must be a type `GET /compute/gpu-options` lists, else 400), `port`, `replicas`, `volumeSize` (its disk; default the model's defaults, else its catalog entry's; a custom model with neither must give it or the deploy is refused 400 naming `resources.disk`; a GPU model needs `gpuType` or a GPU `instanceType`), `gpu`, `cpu`, `memory`, `autoShutdownMinutes`, `scheduleRules`, `autoscaling`, `envVars`, `useSpot` (spot capacity) with `spotFallback` (default true: on-demand when no spot is available; false waits for spot). Every field left out comes from the catalog entry: its `recommendedInstance` (the smallest GPU it runs on; pinned), GPU count and type, and disk. A `gpuType` is checked against the instance, never a setting of its own: one the instance does not carry is refused 400 naming `instanceType` (pass the instance that carries it). A model with no `cpu`/`memory` (GPU or CPU; no catalog entry sets a fixed CPU or memory) gets the live room of its `instanceType` (a CPU catalog model's `t3.medium`/`t3.large`) or else of the smallest machine with its GPU; a size above the largest such machine's room (`GET /compute/pools`, `ai` pool `allowedSizes`) is refused 400 naming it. A model already deployed is deployed again with the settings given, whatever they change (with none given it is started); one that serves goes on until the new version does, so never stop it first. `409` while another deploy of it runs (end that one with `.../cancel-deploy`). A newer catalog version: `POST .../upgrade` | `ai-gateway:write` |
| `POST /ai-gateway/models/:id/cancel-deploy` | Cancel the deploy of a serving self-hosted model's next version, or discard what is left of one that failed; it goes on as it is. `409` when there is none or its version serves already (the first deploy of a model is ended with `stop`) | `ai-gateway:write` |
| `PATCH /ai-gateway/models/:id/resources` | Resize a deployed self-hosted model: `cpu`, `memory`, `disk`, `gpu`, and/or `useSpot` + `spotFallback` (moves it on or off spot); one that serves goes on until its pod of the new size does; a size above its machine's room is refused 400 naming the largest | `ai-gateway:write` |
| `POST /ai-gateway/models/:id/start` | Start a stopped model | `ai-gateway:write` |
| `POST /ai-gateway/models/:id/stop` | Stop self-hosted pod / deactivate third-party | `ai-gateway:write` |
| `POST /ai-gateway/models/:id/upgrade` | Move a self-hosted model to the newer version of its catalog entry, only when its `newerCatalogVersion` is set (list and detail carry it with `dockerfileVersion`); never automatic. Deploys from the catalog Dockerfile, and a model that serves goes on until the new version does; keeps limits, scaling, spot, env vars and its own instance. A catalog instance with a bigger GPU is refused 400 (nothing changed) unless `instanceType` names it: ask the user before naming one. 409 with no newer version or while building/deploying | `ai-gateway:write` |
| `POST /ai-gateway/models/:id/restart` | Restart a running self-hosted model: each pod is replaced once the new one is ready, and it serves throughout; `409` for a third-party model | `ai-gateway:write` |
| `GET /ai-gateway/models/:id/status` | Live deployment status (self-hosted) or db status (third-party). `deploy` `{ id, state, reason, askedBy, version }` follows a self-hosted model's deploy, resize or upgrade: `building`, `rolling_out`, `cancelling`, then `serving`, `failed` (`reason` says why; a model that served still does) or `cancelled` | `ai-gateway:read` |
| `GET /ai-gateway/models/:id/logs` | A self-hosted model's log entries (`type`: build, deployment or runtime; `lines`, `since`, `container`); a third-party model is 409 | `ai-gateway:read` |
| `GET /ai-gateway/models/:id/pod` | What runs a self-hosted model now: `phase`, `restartCount`, each container's `lastTerminated` `reason` (such as `OOMKilled`, out of memory) and `pendingReasons` (no machine has room, an image or mount problem) (such as no GPU machine has room); `404` for a third-party model or when it has no worker. Read it when a model is stuck deploying or restarts | `ai-gateway:read` |
| `GET /ai-gateway/models/:id/metrics` | Runtime metrics | `ai-gateway:read` |

---

## 4. Calling a model (inference)

One request shape for every model, third-party or self-hosted. Pass the model
`_id` (from section 1) as `model`. Set `stream: true` to receive an SSE stream.

```bash
# Chat completion
curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' "$BASE/ai-gateway/chat/completions" \
  -d '{"model":"'"$ID"'","messages":[{"role":"user","content":"Summarize this quarter."}],"max_tokens":300}' \
  | jq '.choices[0].message.content'

# Streaming (SSE)
curl -sN -X POST "${auth[@]}" -H 'Content-Type: application/json' "$BASE/ai-gateway/chat/completions" \
  -d '{"model":"'"$ID"'","messages":[{"role":"user","content":"Write a haiku."}],"stream":true}'

# Images and PDFs: a user message's content is an array of OpenAI chat parts.
# An image needs a model with capabilityConfig.supportsVision; a PDF (type "file",
# file_data a data: URL) needs capabilityConfig.supportsPdf, else 400 naming the model.
# A router sends them only to a member that declares them (400 when none does).
# Self-hosted models declare supportsVision from their Hugging Face image processor.
IMG=$(base64 < chart.png | tr -d '\n'); PDF=$(base64 < report.pdf | tr -d '\n')
curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' "$BASE/ai-gateway/chat/completions" \
  -d '{"model":"'"$ID"'","messages":[{"role":"user","content":[
        {"type":"text","text":"What do the chart and the report say?"},
        {"type":"image_url","image_url":{"url":"data:image/png;base64,'"$IMG"'"}},
        {"type":"file","file":{"filename":"report.pdf","file_data":"data:application/pdf;base64,'"$PDF"'"}}]}]}' \
  | jq '.choices[0].message.content'

# Embeddings
curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' "$BASE/ai-gateway/embeddings" \
  -d '{"model":"'"$EMBED_ID"'","input":"text to embed"}' | jq '.data[0].embedding | length'

# Token count + context window (the reliable way to size a prompt)
curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' "$BASE/ai-gateway/tokenize" \
  -d '{"model":"'"$ID"'","prompt":"how many tokens is this"}' | jq '{count,max_model_len}'
```

| Method / path | Does | Notes |
|---|---|---|
| `POST /ai-gateway/chat/completions` | Chat completion | `model`, `messages` (a user `content` may be parts: `text`, `image_url`, `file` for a PDF), `stream`, `temperature`, `max_tokens`, `response_format` (`{type: json_object}`, or `{type: json_schema, json_schema: {name, schema, strict}}`), `reasoning_effort` (`low`, `medium`, `high`) |
| `POST /ai-gateway/completions` | Text completion | `model`, `prompt`, `stream`, ... |
| `POST /ai-gateway/embeddings` | Embeddings | `model`, `input` |
| `POST /ai-gateway/audio/speech` | Text to speech (returns binary audio) | `model`, `input`, `voice` |
| `GET /ai-gateway/audio/speech/voices` | List TTS voices | |
| `POST /ai-gateway/audio/transcriptions` | Speech to text (multipart file upload) | `model`, `file`, `language` |
| `POST /ai-gateway/audio/translations` | Speech to English text (multipart) | `model`, `file` |
| `POST /ai-gateway/audio/speech-to-speech` | Voice changer: an audio clip spoken in another voice (multipart, returns binary audio) | `model`, `file`, `voice`, `output_format` (`mp3_44100_128`, `pcm_16000`, ...) |
| `POST /ai-gateway/ocr` | A document's or image's text as markdown per page (Mistral OCR wire format) | `model`, `document` (`{type: document_url, document_url}` or `{type: image_url, image_url}`, a link or `data:` URL) |
| `POST /ai-gateway/generations/images` | Image generation, or editing the pictures given | `model`, `prompt`, `image_urls?` (an https URL or a `data:image/` URI each), `n`, `size` (an edit without one keeps the picture's shape) |
| `POST /ai-gateway/generations/3d` | A 3D file (GLB) of a picture, or rigging (async job, its `result.url` the file) | `model`, and the one input the model takes: `image_url` (https or `data:image/`) or `model_url` (a GLB: https or `data:model/gltf-binary`) |
| `POST /ai-gateway/generations/videos` | Video generation (async job; follow with `GET /ai-gateway/generations/:id` until `completed`, its `result.url` the video, or `failed`) | `model`, `prompt`, `duration?`, `aspect_ratio?`, `image_url?` (image to video: an https URL, or a `data:image/` URI where the model takes image data) |
| `POST /ai-gateway/generations/music` | Music generation (async job) | `model`, `prompt` |
| `POST /ai-gateway/generations` | Unified generation (async job) | `model`, `prompt`, `type` (required: image, video or music), `parameters?` |
| `GET /ai-gateway/generations/:id` · `DELETE /ai-gateway/generations/:id` | Poll / cancel a generation job | |
| `POST /ai-gateway/moderations` | Content moderation | `model`, `input` |
| `POST /ai-gateway/rerank` | Rerank documents by relevance | `model`, `query`, `documents` |
| `POST /ai-gateway/decisions` | One-pass typed answers with probabilities, no text (a `modelType: decision` model; see "Decision models" below) | `model`, `state` (string, object or array), `questions` (`{key: {type, instructions, criteria}}`) |
| `POST /ai-gateway/tokenize` | Token count + `max_model_len` | `model`, `prompt` |

All inference routes need scope `ai-gateway:inference`. Video, 3D and music
generation return an async job: poll `GET /ai-gateway/generations/:id` until it
completes.

A `503` means the call was not run (the model is starting, every replica is busy,
or the gateway replica was stopping before it sent it): send it again (the REST
API already sends a stopping replica's "not sent" `503` again itself, up to 5
times, so it rarely reaches you). A gateway rollout cuts no call: a stopping
replica finishes every call and stream it holds. A stream that ends without its
`finish_reason` and `[DONE]` was cut part way: the answer is incomplete. A `502`
whose detail opens `Response lost:` means the call reached the model and its
answer was lost; the model may already have run it, so nothing sends it again
(the gateway, a workflow node, an agent): do not resend it blindly; tell the user.

### Decision models

A **decision model** (`modelType: "decision"`, label "Decision") reads a `state`
once and answers typed questions about it with probabilities. It writes no text.

**Decision model or chat model?** Use a decision model for a frequent, bounded
decision whose answer is one of a few known outcomes: routing (which team,
queue, model or tool), triage (how urgent), gating (go ahead or not). It is far
faster and cheaper than a chat call, so it can sit in front of every request.
Use a chat model when the task needs text, an explanation, several reasoning
steps or tools. The usual pattern: act on clear decision answers, hand
low-probability answers and refusals to a chat model or a person.

Models (list them with `GET /ai-gateway/models?modelType=decision`; never
hardcode an id): TypeSafe "Jev (latest)" `jev-latest` / "Jev 1.13.0"
`jev-1.13.0` (provider `typesafe`, 65,536 context, API endpoint optional),
Alibaba Cloud Model Studio "Qwen decision-model" `decision-model` (provider
`alibaba`, 268,288 context, max 16 questions; the API endpoint is required:
the user's workspace endpoint `https://{WorkspaceId}.{region}.maas.aliyuncs.com`,
refused without it), and the self-hosted catalog model
`nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16` (one L40S-class GPU, `g6e.xlarge`,
32,768 context). All accept `choice`, `noul`, `score`; options per question up to 255.

| Question `type` | `criteria` | Answer fields |
|---|---|---|
| `choice` | object of >= 2 options `{"opt": "description"}` (required) | `choice` (most probable option), `probabilities` per option, `confidence` |
| `noul` | `{"true": "...", "false": "..."}` (optional) | `noul` (probability it is true, 0-1); `probabilities`, `confidence` when the model gives them |
| `score` | array of >= 2 levels, lowest first (required) | `score` (expected level, first level = 0), `probabilities` per level, `legend` when given, `confidence` |

```bash
curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' "$BASE/ai-gateway/decisions" \
  -d '{"model":"'"$DECISION_ID"'","state":{"subject":"Cannot sign in","body":"Our whole team is blocked."},
       "questions":{
         "team":{"type":"choice","instructions":"Which team should handle this ticket?",
                 "criteria":{"billing":"Invoices and payments","access":"Sign-in and accounts","product":"Features and bugs"}},
         "blocking":{"type":"noul","instructions":"Is the customer unable to work?"},
         "urgency":{"type":"score","instructions":"How urgent is it?","criteria":["Can wait a week","Within a day","Within the hour"]}}}' \
  | jq '.answers'
# -> {"team":{"type":"choice","choice":"access","probabilities":{...},"confidence":0.82},
#     "blocking":{"type":"noul","noul":0.73,...}, "urgency":{"type":"score","score":1.4,"probabilities":[0.1,0.4,0.5],...}}
```

- The response is `{id, model, provider, answers, usage}` (not the `{data, meta}`
  envelope); `usage` has `input_tokens`, `output_tokens: 0`, `total_tokens`.
- `{"type": "refusal", "reason": "..."}` means **not answered**: never read it as
  "no" or a low score; escalate it.
- `confidence` is how sure the model is, **not** calibrated correctness. Pick
  thresholds from the user's labelled examples, not from confidence alone.
- `400` before the model is called when a question's type is not one the model
  accepts, or there are too many questions or options; the detail names the
  accepted types (`accepted_question_types`). A model without decision support
  is also `400`. Fix the request; do not retry it unchanged.
- The model page's **Try it** tab (third-party and self-hosted decision models)
  runs a state (text or JSON) and questions (only accepted types offered) and
  shows the choice, a probability bar per option, the confidence, or "Not
  answered" with the reason: point users there to tune wording.
- SDKs: Python `client.decisions.create(model=..., state=..., questions=...)`,
  JS `await client.decisions.create({ model, state, questions })`.
- Workflows: the **Decision** node (`nodeId` `decision-ai`, AI category)
  config: `model` (decision models only) and `questions` (key, type,
  instructions, criteria). Input `state` (text, object or list); unmapped, the
  node's whole input is the state. Outputs `answers` (as the gateway returns
  them), `values` (per key: chosen option, probability of true, or score; `null`
  when refused), `refusals` (reason per key), `model`, `usage`, `decisionId`,
  `responseTimeMs`. Route with a Switch/Case or Conditional node on
  `values.<key>`; a gateway refusal of the request fails the node with its
  reason. STAN's tool for a direct call is `make_decision`.
- Metered by input tokens like other models (no output tokens; a self-hosted
  model's GPU time as usual); only figures are kept, never the state or answers.

---

**Who may call a model.** The gateway lets a caller use only models it owns,
models shared with it (Can edit / Can use), "Allow all users" models and
platform models (admins reach all). Anything else is refused with 403 naming
the model, including a model saved in a workflow before it was unshared.
Workflows, apps and agents call as their owner; a router must be one the caller
may use and calls its members as the router's owner. A router answers chats
and completions only, so its members are chat, multimodal or completion
models (any other type is refused when the router is saved), and it needs at
least one (a router without members is refused). Pick models from
`GET /ai-gateway/models` (section 1: what the user may use), never a hard-coded id.
With `healthCheck.enabled`, each member has a circuit in the router, shared by
every gateway replica: `failureThreshold` failures in a row open it (no traffic),
`intervalSeconds` later it lets `recoveryThreshold` test requests through, and that
many successes close it (a failure reopens it). Read it from
`GET /ai-gateway/routers/:id/stats` (`members[].circuit.state`: closed, open, half_open).

## 5. Guardrails

Guardrails are rules applied to a model's inputs and outputs: PII, data leak
prevention, keyword filters (toxicity, prompt injection, content, profanity),
token limits, rate limits, and a hallucination detector (output: a judge chat model checks the
answer's claims against the request's own messages; `config.output` is `{enabled,
judge_model_id, threshold, action: block|log}`, the threshold the least share of supported
claims that passes). A model's guardrails are `enabled` plus a list of
`rules`; each rule is `{id, template, name, enabled, priority, config}`, where
`template` is an available id from `GET /ai-gateway/guardrails/templates` and `config` holds
that template's settings per direction (`input`, `output`), or the rate
limiter's limits. A rule the gateway cannot enforce is refused with the reason.
Dry-run the rules on sample text before saving them.

```bash
curl -s "${auth[@]}" "$BASE/ai-gateway/guardrails/templates" | jq '.data'   # template ids, directions, available
curl -s "${auth[@]}" "$BASE/ai-gateway/guardrails"    | jq '.data'   # models + guardrail status

RULES='[{"id":"r1","template":"toxicity-filter","name":"Toxicity","enabled":true,"priority":1,
  "config":{"input":{"enabled":true,"keywords":["idiot"],"regex_patterns":[],
  "case_sensitive":false,"action":"block","replacement_text":""}}}]'

# Dry-run the rules on sample text (no model call, nothing recorded)
curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' "$BASE/ai-gateway/models/$ID/guardrails/test" \
  -d '{"direction":"input","input":"you idiot","rules":'"$RULES"'}' | jq '.data'

# Save the full desired state (enabled and rules both required)
curl -s -X PUT "${auth[@]}" -H 'Content-Type: application/json' "$BASE/ai-gateway/models/$ID/guardrails" \
  -d '{"enabled":true,"rules":'"$RULES"'}' | jq '.data'

# What the model's guardrails did
curl -s "${auth[@]}" "$BASE/ai-gateway/models/$ID/guardrail-logs?limit=50" | jq '.data'
```

| Method / path | Does | Scope |
|---|---|---|
| `GET /ai-gateway/guardrails` | Models with guardrail status | `guardrails:read` |
| `GET /ai-gateway/models/:id/guardrails` | A model's guardrail config | `guardrails:read` |
| `PUT /ai-gateway/models/:id/guardrails` | Replace the guardrails (`enabled` and `rules`, both required) | `guardrails:write` |
| `PATCH /ai-gateway/models/:id/guardrails` | Turn enforcement on or off (`enabled`) | `guardrails:write` |
| `GET /ai-gateway/guardrails/templates` | Built-in rule templates | `guardrails:read` |
| `POST /ai-gateway/models/:id/guardrails/test` | Dry-run (`input`, `direction`, `rules`, all required; `grounding`, the context, with a `hallucination-detector` rule) | `guardrails:write` |
| `GET /ai-gateway/models/:id/guardrails/judge-models` | Chat models that may judge the model's answers (a Hallucination Detector's `judge_model_id`) | `guardrails:read` |
| `GET /ai-gateway/models/:id/guardrail-logs` | What a model's guardrails did, newest first (`limit`, `cursor`) | `guardrails:read` |
| `GET /ai-gateway/guardrails/statistics` | Aggregate guardrail stats | `guardrails:read` |

---

## 6. Analytics

Usage and performance for the gateway, in requests and tokens (no price is put
on tokens). Every range route requires `dateRange`: `24h`, `7d`, `30d` or `90d`; one
caller's calls are counted from a time (`since`) instead.

```bash
curl -s "${auth[@]}" "$BASE/ai-gateway/analytics/usage?dateRange=30d"                         | jq '.data'
curl -s "${auth[@]}" "$BASE/ai-gateway/analytics/performance?dateRange=30d&modelId=$ID"       | jq '.data'
curl -s "${auth[@]}" "$BASE/ai-gateway/analytics/time-series?dateRange=7d&granularity=daily"  | jq '.data'
curl -s "${auth[@]}" "$BASE/ai-gateway/analytics/providers?dateRange=90d"                     | jq '.data'
# Per user (paged), and one user's detail; appId: only the calls made through your app, every user's:
curl -s "${auth[@]}" "$BASE/ai-gateway/analytics/users?dateRange=30d&appId=$APP_ID"           | jq '.data'
curl -s "${auth[@]}" "$BASE/ai-gateway/analytics/users/$USER_ID?dateRange=30d&appId=$APP_ID"  | jq '.data'
# One app's (agent's, workflow's) calls of named models since a time, per model:
curl -s "${auth[@]}" "$BASE/ai-gateway/analytics/callers/$APP_ID?since=2026-11-18T09:00:00Z&modelIds=$ID,$ID2" | jq '.data.models'
# ... only the calls of one closed window (one finished answer), the same whenever read:
curl -s "${auth[@]}" "$BASE/ai-gateway/analytics/callers/$APP_ID?since=2026-11-18T09:00:00Z&until=2026-11-18T09:05:00Z&modelIds=$ID" | jq '.data.models'
# Every caller's calls in a closed window, per caller and per model (one user's workflows here)
curl -s "${auth[@]}" "$BASE/ai-gateway/analytics/callers?since=2026-11-18T09:00:00Z&until=2026-11-18T10:00:00Z&modelIds=$ID,$ID2&userId=$USER_ID&callerType=workflow&limit=200" | jq '.data[] | {callerId, callerName, models}'
# One model's use by day (window 24h hourly, 7d or 30d daily), the requests you may count:
curl -s "${auth[@]}" "$BASE/ai-gateway/models/$ID/time-series?window=30d"                    | jq '.data.points'
```

| Method / path | Does | Params |
|---|---|---|
| `GET /ai-gateway/analytics/usage` | The range's totals: requests, tokens, latency, error rate, users, models | `dateRange`, `modelId` |
| `GET /ai-gateway/analytics/performance` | Latency per model (avg, min, max, p95, p99) | `dateRange`, `modelId` |
| `GET /ai-gateway/analytics/time-series` | Requests, tokens, latency, errors per provider per period | `dateRange`, `granularity` (required: `hourly` with `24h` only, or `daily`), `provider` |
| `GET /ai-gateway/analytics/providers` | Per-provider models, requests, tokens, latency, users | `dateRange` |
| `GET /ai-gateway/analytics/callers` | Every caller's calls since a time (up to `until`), most requests first: `callerType`, `callerId`, `callerName` (the name its newest call recorded), `requests`, and `models` with per model `requests`, `inputTokens`, `cachedInputTokens`, `outputTokens`, `reasoningOutputTokens`, `first`, `last`. A call with no caller (your own session or API call) is left out. The requests you may count. Paged. STAN tool `list_ai_usage_callers` | `since` (required), `until`, `modelIds` (required), `userId`, `callerType` (`workflow`, `agent`, `app`, ...), `callerIds` (comma-separated), `limit`, `cursor` |
| `GET /ai-gateway/analytics/callers/:id` | One caller's (app, agent, workflow) calls since a time, per model: `requests`, `inputTokens`, `outputTokens`, `first`, `last` (a model it did not call is left out). An app's calls, whoever made them, for its owner (anyone else: 404); another caller's, the requests you may count. With `until`, only the calls before it: one finished piece of work (an agent's answer) counts the same whenever it is read. STAN tool `get_ai_usage_caller` | `since` (ISO 8601, required), `until` (ISO 8601, after `since`, else 400; omit for up to now), `modelIds` (comma-separated, required) |
| `GET /ai-gateway/analytics/users` | Per user, most requests first: requests (today's too), tokens, latency, errors, guardrail firings, compliance, trend, last active, name and email. Paged | `dateRange`, `appId`, `limit`, `cursor` |
| `GET /ai-gateway/analytics/users/:id` | One user: totals, per model, per day and weekday, by hour, calling workloads, error types, guardrail records | `dateRange`, `appId` |

**Token counts and the prompt cache.** Every model call through the gateway,
streamed or not, reports the vendor's real token counts in one `usage` shape for
every vendor: `prompt_tokens`, `completion_tokens`, `total_tokens` and, each only
when the vendor reported it, `prompt_tokens_details.cached_tokens` (input tokens
read from the vendor's prompt cache, a part of `prompt_tokens`) and
`cache_creation_input_tokens` (input tokens written to it). An agent run's `usage`
sums them over the run's model calls (`references/agents.md` section 5). The
analytics return them wherever they count input tokens, as `cachedInputTokens` and
`cacheCreationInputTokens` beside `inputTokens` (`promptTokens` in
`/analytics/usage`): `usage`, `users`, `users/:id`, `callers/:id`, a model's and an
agent's `time-series`, and a workflow run's `ai-usage`. Each is `null` when no
request counted reported one: not reported, which is not 0.

All analytics routes need scope `ai-gateway:read`. Without `appId` the per-user
routes count whom you may count (an organization admin its members, anyone
else themself). With `appId` they count the calls made through that app, every
user's and nothing else of theirs: for the app's owner; to anyone else the app does not exist (404). An app reading its
own users' usage calls them signed in as its owner.

---

## Checklist
- [ ] List the user's real models (`GET /ai-gateway/models`) and pick an `_id`; never hardcode a model name.
- [ ] Know each model's `type`: third-party needs a provider key; self-hosted may need a spin-up.
- [ ] Provider key value is sent only on `POST /ai-gateway/provider-keys`; never in a URL or log; verify with `/test`.
- [ ] Before relying on a self-hosted model, poll `GET /ai-gateway/models/:id/status` until `active`; on-demand models cold-start on the first call.
- [ ] Same request shape for all inference; pass the model `_id` as `model`; add `stream:true` for SSE.
- [ ] Bounded, frequent decisions (routing, triage, gating) go to a decision model (`POST /ai-gateway/decisions`); act on clear answers, escalate refusals and low-probability answers to a chat model or a person.
- [ ] Guardrails: dry-run the rules with `POST /ai-gateway/models/:id/guardrails/test`, then save `enabled` + `rules` with `PUT /ai-gateway/models/:id/guardrails`.
- [ ] Report the real status and the problem `detail` on failure; do not fabricate a completion.
