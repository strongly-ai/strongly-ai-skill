---
name: strongly
description: >-
  Help the user build on and operate the Strongly.AI platform through its REST
  API, deploying apps (behind the Strongly proxy, with JWT identity and
  artifacts), provisioning addons and data sources, running agents and
  workflows, and using MLOps, the model registry, and the AI Gateway. Use this
  whenever the user mentions Strongly, strongly.ai, a Strongly app/agent/
  workflow/addon/datasource/model, STRONGLY_SERVICES, the Strongly proxy, or an
  X-API-Key / X-Strongly-* header, and whenever you write or edit a
  strongly.manifest.yaml or build an app meant to run on Strongly, even before
  it is deployed.
---

# Strongly.AI

Strongly is a platform for deploying apps, data, models, agents, and workflows on
managed compute. Everything a user can do in the UI is also reachable through
one REST API at `/api/v1`. Your job is to help the user drive that API correctly.

This file is the map. Deep, per-feature detail lives in `references/<feature>.md`
and should be read **on demand**, load a reference only when the task is about
that feature.

## Golden rules

1. **Only use real endpoints.** Every path in this skill maps to a real
   `/api/v1` route. Do not invent endpoints, fields, or query params. If you
   need something not documented here, discover it with a `list`/`GET` call or
   tell the user it may not be exposed, never guess a URL.
2. **Ground answers in the user's actual resources.** Before recommending an
   addon, model, or workflow, `GET` the relevant list and name what the user
   really has. Do not assume a resource exists.
3. **Async operations must be polled, not assumed.** Deploys, builds, model
   spin-ups, and workflow runs return immediately and finish later. After a
   `deploy`/`start`/`run`, poll the matching `status` endpoint until it reports
   ready/running/complete before you claim success or use the resource.
4. **Never handle the user's secrets for them.** The user creates their own API
   key; you use it, you never mint or ask them to paste a password. Treat the
   API key as sensitive, never put it in a URL or log it.
5. **No fabricated success.** If a call errors or a build fails, report the
   status and the error honestly. Do not paper over a failure.

## Authentication: first decide WHERE you are running

Auth works two different ways depending on your execution context. Figure out
which one you're in **before** doing anything else.

**Inside Strongly**, you are running in a Strongly **workspace** (e.g. Claude
Code or Codex in a Strongly workspace) or inside a deployed **app**. Tell by the
environment: `STRONGLY_API_URL` and/or `STRONGLY_SERVICES` are set.
- The platform base URL is already in the environment: **`$STRONGLY_API_URL`**
  (an internal address the platform sets, in every workspace, job and app); its
  REST API is `$STRONGLY_API_URL/api/v1`. Make every API call to it.
- **Links for the user use `$STRONGLY_BASE_URL`**, the platform's public address
  (e.g. `https://app.strongly.ai`). `$STRONGLY_API_URL` cannot be opened from a
  browser, so never give the user a link built from it. A workspace port:
  `$STRONGLY_BASE_URL/api/workspace-proxy/$STRONGLY_WORKSPACE_ID/port/3000/`;
  a deployed app: `$STRONGLY_BASE_URL/apps/<app id>/view`.
- **Auth is handled for you.** The platform injects the caller's bearer token on
  these calls from inside Strongly, so you do **not** set an `Authorization` header, and you
  do **not** ask the user for a key or host. A workspace holds no API key at all;
  API keys are only for calling Strongly from outside it. Just call the API.

```bash
# Inside Strongly: use the injected base URL, no auth header needed.
curl -s "$STRONGLY_API_URL/api/v1/apps"
```

**Outside Strongly**, you are running anywhere else (Claude Code on a laptop, a
CI job, any external client). None of the `STRONGLY_*` env vars are set.
- You must supply the **host**: `<HOST>/api/v1`, where `<HOST>` is the user's
  Strongly deployment (e.g. `https://app.strongly.ai`, or their self-hosted host).
  Ask the user for it; never hardcode a public one.
- Authenticate with an API key header: **`X-API-Key: <key>`** on every request.
  The user creates a key in the UI under **Settings → API Keys** (a.k.a.
  Profile → Security → API Keys). You never mint one or ask them to paste a
  password, only the API key.

```bash
# Outside Strongly: explicit host + API key.
curl -s -H "X-API-Key: $STRONGLY_API_KEY" "$HOST/api/v1/apps"
```

Either way the request shape (paths, bodies, envelope) is identical, only the
base URL and auth differ. Below, `$BASE` means `$STRONGLY_API_URL/api/v1` inside
Strongly or `$HOST/api/v1` outside.

**Scopes.** API keys carry scopes (`apps:write`, `apps:deploy`,
`workflows:write`, `artifacts:read`, …); a call returns `403 scope-required` if
the key lacks one. Tell the user which scope to add rather than working around
it. (Calls from inside Strongly carry the caller's own permissions.)

**Response envelope.** Success is `{ "data": …, "meta": { "requestId" } }`. A list
is `{ "data": [...], "meta": { "total", "limit", "nextCursor" } }`: pass
`nextCursor` back as `cursor` for the next page (`null` on the last page); `limit`
is at most 200 (default 50; a larger one is capped, and `meta.limit` is the limit applied); fixed
catalogs (templates, base models, hardware tiers) are plain arrays. A list item
is a summary (id, name, status, owner, timestamps, a few key fields); the get
route returns the full record. Errors
are RFC 9457 problem details (`application/problem+json`):
`{ "type", "title", "status", "detail", "code", "requestId", "errors"? }`. Read
`data` on success; surface `detail` (and `code`) on failure: a `400
validation-error` names the field and what it expected (`Expected string, got
number in field name`). A `403 plan-required` means the organization's Strongly
Cloud plan does not include it (more developers or app users than the plan
takes, a Pro or Team feature, a GPU workload during a trial): tell the user
the `detail`, which names the plan to upgrade to on the Billing page; never
retry or work around it. JSON fields are camelCase.

**Design.** Paths are grouped by product area (`/apps`, `/workflows`, `/agents`,
`/library/…`, `/primitives/…`, `/mlops/…`, `/ai-gateway/…`, `/finops/…`,
`/governance/…`). Updates are `PATCH` with only the fields to change, as a JSON
Merge Patch: a field set to `null` is removed (refused with `400` for one the
resource must keep), any other value replaces that field whole, and a map such as
a node's `config` is patched key by key the same way; actions are
`POST …/:id/{verb}` (`start`, `stop`, `deploy`, …). Sharing is the same on every
resource: `GET …/:id/permissions`, `POST …/:id/permissions/members`
`{ userId, role }` (a user has one role: posting again with another role changes it), `DELETE …/:{name}Id/permissions/members/:userId` (`:appId`, `:workflowId`, …),
`PATCH …/:id/permissions { visibility }`. The full contract is served at
`GET /api/v1/openapi.json`.

**Idempotency.** A `POST` that creates something, starts work or has a one-off
side effect takes an optional `Idempotency-Key: <uuid>` you generate before the
first attempt; resend with the SAME key when the connection drops. Same key and
body within 24 h (per caller and route): the first answer again, with
`Idempotent-Replayed: true`, nothing done twice. Same key, other body: `422
idempotency-key-reused` (never retry; new key). First request still running:
`409 idempotency-key-in-use` with `Retry-After`: wait, resend with the same key.
Only a 2xx binds the key (after an error the same key runs again, except that a
workspace or workflow `execute` answers the execution or run the key already
started); a `202` carries `Location`. Ignored on start/stop/restart of an existing workload, read-like POSTs
(search, validate, predict) and AI Gateway inference, and never used on
GET/PUT/PATCH/DELETE. The Python SDK sends a fresh key on every POST and reuses it
on its retries.

**Discovery.** List endpoints (`GET /api/v1/<resource>`) accept `limit`,
`cursor`, `sort` (`-createdAt,name`), and usually `q` (free-text search). Resource ids are opaque strings
(for example `app-dk8s1o8gwr03`, `project-vHPyNBcx3RSxs6Nsv`, `yeqemejxnqn7it66n`):
take them from a list or create response, never build or guess one, and pass them
in the path (`/api/v1/apps/<id>`).

## The three things that make Strongly apps different

If the task involves **apps**, three platform mechanics matter. Full detail is in
`references/apps.md`; the essentials:

- **The Strongly proxy.** Apps are reached only through a platform proxy, never a
  bare port: deployed at `/api/proxy/<app>/` on a platform without an apps domain,
  or at the ROOT of its own host `https://<slug>.<apps domain>/` (and each custom
  domain; paths unchanged) on one with an apps domain (`address` from
  `GET /apps/:id`; a browser or a script with an API key uses the `address`,
  while a workload inside the platform always calls
  `$STRONGLY_API_URL/api/proxy/<app>/`, in every mode);
  `/api/workspace-proxy/<workspace>/port/<port>/` while running in a workspace.
  The proxy strips its prefix. Apps build every link, asset path, router
  basename, redirect and client API base from `STRONGLY_URL` only (use
  `STRONGLY_URL`; the platform sets it: `''` at the root of the app's own host,
  `/api/proxy/<app>` without an apps domain; empty means the root, not missing);
  getting this wrong is the usual cause of a blank React screen. Never hard-code
  `/api/proxy/<app>`. A workspace sets no `STRONGLY_URL`. Listen on `PORT`, else
  3000. The proxy is also the trust boundary.
- **Identity via one header.** The proxy injects the signed-in user as a JWT in
  `X-Strongly-User-Token` (and convenience `X-Strongly-User-*` headers). Apps
  **decode** it (they never see the signing secret) to know who the user is, with
  no login screen. Forwarding it on the platform's agent routes gives each user
  their own agent (apps reference, "An agent for each user").
- **Wiring via `STRONGLY_SERVICES`.** Connected addons, data sources, AI models,
  and workflows arrive as a JSON env var `STRONGLY_SERVICES`. The app reads
  connection strings and model endpoints from there instead of hardcoding them.

## The app manifest: never guess its fields

Every app has a `strongly.manifest.yaml` in its root, and the build refuses one
with an unknown field or an invalid `type`, naming it. Write it in this format
the first time, while you are building the app, not only when you deploy it:

```yaml
version: "1.0"
type: nodejs            # react | nodejs | static | fullstack | flask | rshiny | mcp_server | custom
name: my-app
description: What the app does

ports:
  - port: 3000          # the port the app listens on; PORT is set to it
    name: http

health_check:
  path: /health

runtime:
  command: npm start    # optional; how the app starts
```

`env[]` entries are a list of `{name, value}`, never a map. Volumes, addons, data
sources and AI models are connected on the app (`references/apps.md` §2 and §4),
never in this file. Read `references/apps.md` §6 for every key before adding any
other field.

## Feature routing

Read the matching reference before doing detailed work in that area:

| The user is asking about… | Read | Key REST prefixes (under `$BASE`) |
|---|---|---|
| Building, deploying or serving **apps**: writing `strongly.manifest.yaml`, the proxy, JWT identity, artifacts | `references/apps.md` | `/apps`, `/library/artifacts` |
| **Addons** (managed Postgres/Mongo/Redis/… provisioned by Strongly) | `references/addons.md` | `/addons`, `/addon-types` |
| **Data sources** (connect EXTERNAL DBs/warehouses/object stores; data prep) | `references/datasources.md` | `/data-sources`, `/ai-gateway/data-forge` |
| **Agents** (deploy & chat with Strongly Agents) | `references/agents.md` | `/agents` |
| **Knowledge bases** (documents an agent searches and reads; create, fill, share) | `references/agents.md` §8 | `/library/knowledge-bases` |
| **Workflows** (build/run node graphs, batch + streaming) | `references/workflows.md` | `/workflows`, `/workflow-nodes`, `/workflows/-/executions`, `/workflows/alert-rules`, `/streaming-workflows`, `/streaming-sessions` |
| **MLOps** (AutoML, experiments, fine-tuning, feature store, inference) | `references/mlops.md` | `/mlops/automl-jobs`, `/mlops/experiments`, `/ai-gateway/fine-tuning-jobs`, `/mlops/feature-stores` |
| **Model registry** (register/version/deploy models) | `references/model-registry.md` | `/mlops/models` |
| **Model evaluation** for registry models (prediction records, Record inputs, actuals, the model card) | `references/model-evaluation.md` | `/mlops/models/:id/actuals`, `/mlops/models/:id/monitoring`, `/mlops/models/:id/predictions` |
| **Drift** for registry models (baselines, analyses, results, schedule) | `references/drift.md` | `/mlops/drift`, `/mlops/models/:id/drift-analyses`, `/mlops/models/:id/baselines` |
| **AI Gateway** (call 3rd-party & self-hosted models, decision models, keys, guardrails, analytics) | `references/ai-gateway.md` | `/ai-gateway/models`, `/ai-gateway/provider-keys`, `/ai-gateway/chat/completions`, `/ai-gateway/decisions`, `/ai-gateway/guardrails` |
| **Compute** (workspaces, environments, clusters, node pools, volumes, code sessions) | `references/compute.md` | `/workspaces`, `/environments`, `/compute`, `/volumes`, `/code-sessions` |
| **Projects** (project + filesystem + Kanban board) | `references/projects.md` | `/projects`, `/projects/:id/board` |
| **Governance** (policies, gates, evidence, guardrails) | `references/governance.md` | `/governance`, `/ai-gateway/guardrails` |
| **FinOps** (costs, budgets, resource groups) | `references/finops.md` | `/finops` |
| **Marketplace** (browse & deploy offerings, metered usage) | `references/marketplace.md` | `/marketplace/items`, `/marketplace/usage-events` |
| **Library primitives** (memory, rules, prompts, tasks, skills, preferences, pools) | `references/library.md` | `/primitives/memories`, `/primitives/rules`, `/library/prompts`, `/primitives/tasks`, `/library/skills`, `/primitives/preferences`, `/library/pools` |
| **Imprints** (installable skill + memory bundles) | `references/imprints.md` | `/library/imprints` |
| **A/B testing** (compare registry models on live traffic + experiments) | `references/ab-testing.md` | `/mlops/ab-tests` |
| **Avatars** (talking avatars: 3D, portrait, real-time lip-sync) | `references/avatars.md` | `/avatars` |
| **Account, org, notifications, Inbox, GitHub connection** (profile, members, credits, invitations, alerts, messages agents such as STAN send the user, the GitHub token STAN reads repositories with) | `references/account.md` | `/me`, `/users`, `/organizations`, `/me/notifications`, `/me/inbox-messages`, `/me/github-connection` |
| Doing any of the above **in Python** (e.g. inside a workspace or a training script) | `references/python-sdk.md` | the `strongly` package (`pip install strongly-ai`) |

Prefixes are a hint, not the contract: the reference for each area lists the exact
paths, methods, and params. Do not guess a path from the prefix. When you're
unsure which area a request falls in, list the relevant resource first
(`GET $BASE/apps`, `/agents`, `/workflows`, …) to orient, then load the reference.

## After a platform update: `platformUpdatePending`

The platform brings running resources up to a new platform version by itself
(apps restart with no downtime, agents redeploy, deployed workflows redeploy
their deployed version, models update in place). A resource it did not restart
carries `platformUpdatePending: true` on its record until it is restarted:

| Resource | Why it waits | Restart that applies it |
|---|---|---|
| Workspace (running) | A restart ends open notebooks and terminals | `POST /workspaces/:id/restart` |
| Add-on (running) | Its probes or server settings changed; a restart restarts the database | `POST /addons/:id/restart` |
| App, agent, deployed workflow | The platform's restart was refused for its user (access, budget, governance) | `POST /apps/:id/restart`, `POST /agents/:id/redeploy`, `POST /workflows/:workflowId/versions/:id/deploy` with its `deployedVersionId` |

Tell the user which of their resources need a restart and what it interrupts;
restart one only when they agree.
