---
name: strongly
description: >-
  Helps the user build on and operate the Strongly.AI platform, through the
  Strongly MCP server's tools when it is connected, the Strongly CLI for files
  on this computer, or the REST API: deploying apps (behind the Strongly proxy,
  with JWT identity and artifacts), provisioning addons and data sources,
  running agents and workflows, asking STAN, and using MLOps, the model
  registry, and the AI Gateway. Use this whenever the user mentions Strongly,
  strongly.ai, STAN, a Strongly project/workspace/app/agent/workflow/addon/
  datasource/model, STRONGLY_SERVICES, the Strongly proxy, the strongly CLI, or
  an X-API-Key / X-Strongly-* header, wants to run Blender from
  Claude, and whenever you write or edit a
  strongly.manifest.yaml or build an app meant to run on Strongly, even before
  it is deployed.
---

# Strongly.AI

Strongly is a platform for deploying apps, data, models, agents, and workflows on
managed compute. Everything a user can do in the UI is also reachable through
one REST API at `/api/v1`, and the same operations are tools on the Strongly MCP
server. Your job is to help the user drive Strongly correctly, through the right
one of those (see "How you reach Strongly" below).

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
4. **Never handle the user's secrets for them.** Connected through the Strongly
   MCP server or the Strongly CLI, the user is already signed in: never ask for
   an API key, a host or a password. Calling the REST API from outside Strongly,
   the user creates their own API key; you use it, you never mint one or ask
   them to paste a password. Treat the API key as sensitive, never put it in a
   URL or log it.
5. **No fabricated success.** If a call errors or a build fails, report the
   status and the error honestly. Do not paper over a failure.

## How you reach Strongly: decide this first

There are four ways to reach Strongly. Check them in this order **before** doing
anything else, and use the first that applies.

### 1. The Strongly MCP server is connected: use its tools

You are in an AI client (Claude Code, Claude, Codex, ChatGPT, Cursor, VS Code,
Gemini CLI, Windsurf, …) where the Strongly MCP server is connected: you have
tools such as `list_projects`, `list_apps`, `get_app_status`, `search_tools`,
`call_read_tool`, `call_tool`, `ask_stan` and `search_docs` from a server named
`strongly` (or `strongly-<host>` for a second install).

- **Use the tools, not the REST API.** The user signed in to their Strongly
  install when they connected the server (OAuth), and every tool runs as them,
  with their permissions. Never ask for an API key or a host, and never fall
  back to `curl` with a key.
- **The listed tools are the common ones.** For anything else, call
  `search_tools` with what you want to do ("start a workspace", "roll back an
  app", "read a workflow run's logs"). Each result names its `callWith`: read
  the tool's arguments with `describe_tool`, then call it through that
  dispatcher: `call_read_tool` for a tool that only reads, `call_tool` for one
  that changes something (each refuses the other's tools). Do not tell the user
  something cannot be done before searching.
- **The references still apply.** A tool takes the same fields and returns the
  same `data` as the REST route it wraps, so read `references/<feature>.md` for
  what a field means, which values it takes and what to poll. Paths and headers
  in the references are for the REST API only.
- **Hand multi-step builds to STAN when the user asks for STAN.** `ask_stan`
  starts or continues a STAN session (a new one needs a chat `modelId` from
  `list_ai_models`) and answers at once with a `runId` and the session's link
  in the dashboard: give the user that link. Then call `ask_stan` with only
  that `runId` to wait for STAN's answer. STAN goes on whatever happens to the
  wait: if it ends early (your client's own time limit) or answers that STAN is
  still working, call it again with the same `runId`; never ask the same thing
  anew, which starts a second run.
- **Training calls wait for the training.** Over the MCP server,
  `create_fine_tuning_job`, `create_automl_job` and `run_job` (like `deploy_app`
  and `execute_workflow`) are followed to their end: a task (`tasks/get`) for a
  client that takes tasks, otherwise the call itself is held with progress
  until the job or run ends (no deadline); a client that asks for no progress
  is answered at once with the read that follows it. A failure ends it at once, as an
  error with `failure`: the phase, the error, the log lines, how the worker
  ended, the cause and two things to try (STAN's `training-debug` playbook).
  Offer those two options to the user; do not poll or sleep yourself.
- **STAN's offer and notes.** A tool result may end with a text block from
  STAN (`_meta["ai.strongly/stan"]`). Until the user answers, each connection
  is offered once (and once more when something it started fails): pass the
  offer to the user and, when they answer, make the call the offer names:
  `call_tool` with name `update_stan_copilot` (not listed) and arguments
  `{"mode": ...}`, `off`, `suggest` or `alongside` ("fine", "stop" or "no" means `off`;
  one setting for all their MCP clients). Never answer it for them. If its
  answer carries a `note` (STAN has no model yet), tell the user. A block
  starting "STAN:" is a note about a resource this connection worked on that
  needs attention (sent once, also to their Agent Inbox): tell the user, then
  read why with the call it names. At alongside a later note is STAN's
  diagnosis ("What failed / Why / Try X or Y"): offer the user those options
  and make the call they choose; do not re-run your work otherwise. A fix STAN
  holds waits for the user's OK in their Agent Inbox. You act; STAN advises.
- **How-to questions: `search_docs`.** For "how do I…" or "what does this
  setting mean" about Strongly, call `search_docs` and answer from its passages
  with their docs.strongly.ai links, rather than from memory.
- **A refused tool says why.** A missing scope means the user approved less at
  sign-in: most clients reopen the approval page for the one scope needed;
  otherwise tell them to reconnect the server and approve the access the task
  needs, never to create an API key instead. A tool "outside what this
  connection is narrowed to" means the server was added with a narrower URL.
- **Narrower connections.** Users who want fewer tools add a narrower URL
  instead of `<HOST>/mcp`: `<HOST>/mcp/readonly` (reads only, no `call_tool`,
  `ask_stan` or `update_stan_copilot`), `<HOST>/mcp/x/<toolset>` (one area: `account`, `apps`, `data`,
  `projects`, `agents`, `workflows`, `ai-gateway`, `mlops`, `library`,
  `governance`, `finops`, `stan`; add `/readonly` for both), or `?project=<id>`
  on any of them (only tools that work inside that project, with `projectId`
  filled in).

### 2. Files on this computer: the Strongly CLI

The MCP server runs on the Strongly install and cannot read this computer's
files. For work on local files (deploy a folder, copy code to or from a
workspace, upload local data to a volume, follow logs live, open a workspace
terminal), use the Strongly CLI:

| Task | `strongly-local` MCP tool | Terminal command |
|---|---|---|
| Deploy a local folder as an app | `deploy_local_folder` | `strongly deploy [folder] [--app <app>] [-m "what changed"]` |
| Copy text files into a workspace's project code | `push_to_workspace` | `strongly push <path> <workspace>` |
| Copy a workspace's project code here | `pull_from_workspace` | `strongly pull <workspace> [dest]` |
| Upload files of any type to a volume | `upload_to_volume` | `strongly upload <path> <volume>` |
| Follow an app's logs | `follow_app_logs` | `strongly logs -f <app> [--since 10m] [--grep error]` |
| Open a terminal in a workspace | `open_workspace_terminal` | `strongly terminal <workspace>` |

- Use the `strongly-local` server's tools when they are listed; otherwise run
  the terminal command (ask before running anything that changes the user's
  resources).
- A deploy, push, pull or upload still working after about 40 seconds answers
  `"status": "running"` with a `jobId`: call `get_local_job` with it until it
  ends (`cancel_local_job` stops it).
- A new app needs a size: an `environmentId`, or `cpu` and `memory`. Ask the
  user; never pick one silently.
- If neither the tools nor the `strongly` command exist, tell the user to
  install the CLI (`brew install strongly-ai/tap/strongly`, or
  `curl -fsSL https://www.strongly.ai/install.sh | sh`) and run
  `strongly setup <client>` (`claude`, `codex`, `cursor`, `vscode`, `windsurf`,
  `antigravity` or `gemini`). It signs them in at Strongly Cloud
  (`https://cloud.strongly.ai`) by default; add `--server <their Strongly address>` for
  another install, such as a company's own (`strongly login --server <url>` switches the
  CLI to it). It signs them in through the browser and adds the local tools. Do
  not zip and upload the folder through the REST API with an API key instead.

### 3. Inside Strongly

**Inside Strongly**, you are running in a Strongly **workspace** (e.g. Claude
Code or Codex in a Strongly workspace) or inside a deployed **app**. Tell by the
environment: `STRONGLY_API_URL` and/or `STRONGLY_SERVICES` are set.
- The platform base URL is already in the environment: **`$STRONGLY_API_URL`**
  (an internal address the platform sets, in every workspace, job and app); its
  REST API is `$STRONGLY_API_URL/api/v1`. Make every API call to it.
- **Links for the user use `$STRONGLY_BASE_URL`**, the platform's public address
  (e.g. `https://cloud.strongly.ai`). `$STRONGLY_API_URL` cannot be opened from a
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

### 4. Outside Strongly, without the MCP server: the REST API

**Outside Strongly**, without the MCP server (a program or script that calls
Strongly, a CI job, an AI client where the server is not connected), none of
the `STRONGLY_*` env vars are set.
- In an AI client, offer to connect the Strongly MCP server first:
  `strongly setup <client>`, or the client's own way to add `<HOST>/mcp` as a
  remote MCP server (the user signs in through the browser). Use an API key
  only when the user prefers it, or for a program that runs on its own.
- You must supply the **host**: `<HOST>/api/v1`, where `<HOST>` is the Strongly
  install the user signs in at: `https://cloud.strongly.ai` (Strongly Cloud, the
  default) or another, such as their company's own. Ask which when it is not
  clear; never guess any other host.
- Authenticate with an API key header: **`X-API-Key: <key>`** on every request.
  The user creates a key in the UI under **Settings → API Keys** (a.k.a.
  Profile → Security → API Keys). You never mint one or ask them to paste a
  password, only the API key.

```bash
# Outside Strongly: explicit host + API key.
curl -s -H "X-API-Key: $STRONGLY_API_KEY" "$HOST/api/v1/apps"
```

Inside or outside, the REST request shape (paths, bodies, envelope) is
identical, only the base URL and auth differ. Below, `$BASE` means `$STRONGLY_API_URL/api/v1` inside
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

**Who may do what** is one policy on every resource: its owner does everything; an
`editor` changes its content (and starts, stops, deploys it) but never deletes,
shares, publishes or hands it over; an admin governs what they reach (reads,
starts, stops, deploys, reviews, changes sharing, reassigns the owner, deletes)
but changes another person's content only when they own it or were added as an
`editor`. A call outside the user's rights on a resource they can see answers
`403` with the reason (say so and name who can do it: the owner, or an admin for
governance); on one they cannot see, `404`. An admin who must change someone
else's content is added as an `editor` first (`POST …/:id/permissions/members`),
which shows on the resource's sharing.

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

**Discovery.** List endpoints (a `GET` on a collection, such as `GET /api/v1/apps`) accept `limit`,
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
| **Governance** (policies, gates, agent action rules, evidence, guardrails) | `references/governance.md` | `/governance`, `/ai-gateway/guardrails` |
| **FinOps** (costs, budgets, resource groups) | `references/finops.md` | `/finops` |
| **Marketplace** (browse & deploy offerings, metered usage); **Blender on Strongly**: install, start, connect, add-ons (§5) | `references/marketplace.md` | `/marketplace/items`, `/marketplace/usage-events` |
| **Library primitives** (memory, rules, prompts, tasks, skills, preferences, pools) | `references/library.md` | `/primitives/memories`, `/primitives/rules`, `/library/prompts`, `/primitives/tasks`, `/library/skills`, `/primitives/preferences`, `/library/pools` |
| **Imprints** (installable skill + memory bundles) | `references/imprints.md` | `/library/imprints` |
| **A/B testing** (compare registry models on live traffic + experiments) | `references/ab-testing.md` | `/mlops/ab-tests` |
| **Avatars** (talking avatars: 3D, portrait, real-time lip-sync) | `references/avatars.md` | `/avatars` |
| **Account, org, notifications, Inbox, GitHub connection** (profile, members, credits, invitations, alerts, messages agents such as STAN send the user and their forwarding by email and push, the GitHub token STAN reads repositories with and your own workspaces get as GH_TOKEN) | `references/account.md` | `/me`, `/users`, `/organizations`, `/me/notifications`, `/me/inbox-messages`, `/me/inbox-forwarding`, `/me/github-connection` |
| **Operating what you built**: verify a deploy (build, rollout `reason`/`logTail`, health), fix a failed build from its logs, watch workflow runs (spans, dead letters, alert rules) and agents, rightsize from FinOps savings, test with saved test cases, push and open pull requests from a workspace | `references/operate.md` | `/apps/:id/build-status`, `/apps/:id/status`, `/workflows/-/executions`, `/finops/costs/savings`, `/workflows/:id/test-cases` |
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
