# Workflows

A Strongly **workflow** is a graph of **nodes** (trigger, sources, transforms, AI,
control-flow, destinations) wired by **connections**. The platform runs it two
ways: **batch** (a graph that runs to completion per trigger, the default) and
**streaming** (a long-lived real-time session, e.g. a voice agent). Everything is
reachable through `/api/v1`: discover node types, build the graph, validate, run
and verify, then deploy.

Read this when the task is: building or editing a node graph, running a workflow
and confirming its output, deploying it so a trigger URL goes live, or operating a
streaming (voice/real-time) workflow.

**Auth** follows `SKILL.md`. Show it once, send it on every call:

```bash
BASE="$HOST/api/v1"; auth=(-H "X-API-Key: $STRONGLY_API_KEY")   # outside Strongly
# Inside Strongly (workspace/app): BASE="$STRONGLY_API_URL/api/v1"; no auth header.
```

`$BASE` is whichever applies. Scopes used below: `workflows:read`,
`workflows:write`, `workflows:execute`; streaming adds `streaming-workflows:read`,
`streaming-workflows:deploy`, `streaming-sessions:read`, `streaming-sessions:write`.
Responses use the standard envelope (see `SKILL.md`): `data` on success, lists page with `cursor` / `meta.nextCursor`, and a failure is problem details whose `detail` and `code` to surface. Ids are opaque strings: take them from a list or create response.

The happy path: **discover nodes -> build -> validate -> execute + poll to a real
passing run -> deploy -> relay the invocation URL.** Never report a workflow ready
off anything but a settled, non-empty execution.

---

## 1. Discover node types (never hardcode them)

The catalog is data, not a fixed list. Query it and match the user's intent to a
real `type` + `category`.

```bash
# Search the catalog (natural-language search works: "http request" -> api,
# "language model" -> llm, "loop over items" -> loop).
curl -s "${auth[@]}" "$BASE/workflow-nodes?q=loop&limit=10" | jq '.data'

# Filter by category or execution mode.
curl -s "${auth[@]}" "$BASE/workflow-nodes?category=triggers" | jq '.data'
curl -s "${auth[@]}" "$BASE/workflow-nodes?workflowType=streaming" | jq '.data'

# Get a node's full config schema + input/output definitions before you use it.
# Pass ?category for a type that exists as BOTH a source and a destination.
curl -s "${auth[@]}" "$BASE/workflow-nodes/postgresql/schema?category=destinations" | jq '.data'
```

**Search the catalog before writing code.** For every step you would otherwise
put in a `code` node, search `/workflow-nodes?q=` for what the step DOES
(not "code"), in at least two phrasings ("parse JSON string" / "convert JSON
text to object"; "group and sum" / "aggregate by key"; "look up a value" /
"join two datasets"; "compare records"; "split text into chunks"; "parse CSV /
XML / Excel / PDF"), and use the node that does it. The catalog has ~480 nodes
(parsers, aggregation, lookup, merge, compare, chunking, formatting and more);
input mappings and `set-fields` also cover most reshaping with no extra node.
Use a `code` node only when those searches find nothing that does the step, and
say which searches you ran.

Categories are `triggers`, `sources`, `transform`, `ai`, `agents`,
`control-flow`, `destinations`, `utilities`. Some connector types
(`postgresql`, `mysql`, `mongodb`, `s3`, ...) exist as **both** a source and a
destination with different fields, so disambiguate with `category`.

Wire real connections, not invented ones. List what the user actually has:

| Method | Path | Purpose |
|---|---|---|
| GET | `/workflow-nodes` | List/search node types (`q`, `category`, `type`, `workflowType`, `active`, `isSystem`, `limit`, `cursor`) |
| GET | `/workflow-nodes/:id/schema` | Full config schema + I/O for a type (`?category` to disambiguate) |
| GET | `/workflow-nodes/:id` | One node type by id |
| GET | `/workflow-nodes/suggest-mappings` | Compare two types: source output fields, target input fields, suggested mappings (`sourceType`, `targetType`, optional categories) |
| GET | `/workflow-nodes/services/data-sources` | Connected data sources usable as nodes |
| GET | `/workflow-nodes/services/addons` | Connected addons usable as nodes |
| GET | `/workflow-nodes/services/models` | AI models the gateway will serve |
| GET | `/workflow-nodes/services/data-source-fields/:id` | Credential fields a datasource type needs |
| POST | `/workflow-nodes` | Register a REUSABLE custom node type. |
| PATCH | `/workflow-nodes/:id` | Update a custom node type (only the fields sent change) |
| DELETE | `/workflow-nodes/:id` | Delete a custom node type. For one-off logic inside a single workflow that no catalog node does, use the built-in `code` node instead. |
| POST | `/workflow-nodes/:id/duplicate` | Copy an existing node type into a new editable custom node ("copy & edit"), then edit it with `PATCH` |

Data sources, addons, and models come from their own areas
(`references/datasources.md`, `references/addons.md`, `references/ai-gateway.md`);
the `services/*` routes above just list what is connectable as a node here.

A custom node's packages (`functionDefinition.pipDependencies`, requirements.txt
format) install once per worker pod for each node version, shared by every item
running in parallel. Its code (and that of `code`, `exec`, `code-interpreter`,
`web-agent` (its captures, full-page screenshots and downloads, come back as
`captures[]` and are saved as Library artifacts) and `ssh`'s clients; ssh upload/download carry `content`, no local paths) runs in the pod's sandbox container (`exec` has no `cwd`; env = PATH,
LANG, LC_ALL, TERM, TMPDIR, USER plus its `env` input): no cloud or cluster identity, none of the worker's env; platform calls
(storage, state, metrics, connected nodes) work through the worker. `self.get_addon()`
/ `self.get_datasource()` see only the add-ons and data sources its own config names
(`addonId`, `dataSourceId`, or a key ending in `AddonId`/`DataSourceId`). The Milvus source, destination and Semantic Memory nodes are
safe inside a Loop or Map with several parallel workers and pods.

The `llm` node's live output is at **`data.response`** (the model text), and its
model goes under **`config.model`** as a real model id from
`/workflow-nodes/services/models` (never a vendor name like `gpt-4o-mini`). If it
returns a JSON object (`config.defaultResponseFormat: "json_object"`), `response`
is a JSON string, so add a `json-parser` node with `inputMappings
{"text": "data.response"}`: its output `data` is the parsed object, so
downstream nodes read `data.<field>`.

To check extracted items against their sources before loading them, use
`source-verification` (read its schema and README first). It calls no model: its
`config.operation` steps wrap the platform's nodes. `plan` (inputs `itemsFile`,
`sourcesFile`, optional `previousFile`: JSONL paths in run storage) runs the exact
checks and outputs `data.items`, one loop item per judge call -> `loop` over them ->
`llm` (userPrompt, systemPrompt, responseFormat and, when present, temperature mapped
from `data.currentItem.*`; leave the llm's `defaultTemperature` unset) -> `retry` ->
`answer` (asks again once through `data.reask`) -> `kept` -> merge -> `collect`
(`verdictsFile`, `totals`, `counts`). `plan` needs `config.model` (the judge:
certified strict json_schema) and `config.producingModel` (the model that produced
the items; the same model as judge is refused, another model of the same vendor is
fine). Temperature 0 is sent only to a judge certified to accept one. Set
`config.selfAgreement` (share of calls, 0 < s <= 1) to judge a sample twice
(`pass: 2` loop items); `collect` then outputs `selfAgreement` (`rate`,
`disagreedItemIds`); plan such a run without `previousFile`. Every loop item and
answer carries `planFile`, so `collect` after the merge reads the plan from the
answers; when `plan` leaves no calls (`data.counts.calls == 0`) route a conditional
straight to `collect` with `planFile <- data.planFile`. `plan` also outputs
`data.report` (counts and item ids only: items per kind, verdicts settled per layer,
`toJudge`, `batches`, `estimatedTokens`, `deterministicFails`); end a run after `plan`
for a dry run that calls no model. For C-CDA sources, `ccda-parser` records carry a
`locator`; the same node given `{file, locators, maxChars?}` returns each located
element's source text (`data.located`) to hand the judge as the item's source.

A `code` node can log its own run metrics: `metric(name, value, unit)` in its
Python (e.g. `metric("values redacted", n, "count")`) records a span metric with
the node as source, shown in the run's Execution Metrics. `value` is a finite
number, `unit` optional text; a bad argument fails the node. In
`runOnceForEachItem` each item's calls count. A metric is saved only when a node
logs it (`log_metric` in a node, `metric` in Code): the platform adds none of
its own, and token counts are not metrics (see the run's AI usage below). A
metric call returns once the metric is recorded: while the platform cannot take
it, it waits and sends it again; one the platform refuses fails the node naming
it (never lost silently).

---

## 2. Build a workflow in one call

`POST /workflows/build` submits the **complete graph at once**: every node (with
`config` and `inputMappings`) and every connection. Prefer it over creating an
empty workflow and adding nodes one at a time.

A node's version is fixed when it is added (`POST /workflows/build`,
`add_node`, an import, a template): the published version its `nodeVersion`
names, older ones included, else the latest published version of its catalog
node; saves, draft runs and deploys never change it. To pin a node to a
specific version (e.g. to match another instance), name `nodeVersion` in
`POST /workflows/build` or `add_node`, or set it on an existing node with
`PATCH /workflows/:workflowId/nodes/:id` (`update_node`); a version that is
not published is refused (400) and the error lists the published ones. An export
carries each node's `nodeVersion` and an import pins exactly it. A
template always takes the latest.

An input that is also a setting (a database source's `query`, the REST API
source's `url`, Google Sheets' `spreadsheetId`/`range`) takes its mapped value
when `inputMappings` maps it, and the `config` value otherwise: map it to make
the setting come from upstream data. A mapping passes an empty value as it is
(a path to `null`, `""`, `[]` or `{}` sets the input to it); only a path that
holds nothing leaves the input unset.

```bash
WID=$(curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' \
  -d '{
    "name": "Enrich records",
    "nodes": [
      {"id":"in","type":"webhook"},
      {"id":"loop","type":"loop","inputMappings":{"items":"data.body.records"}},
      {"id":"llm","type":"llm","config":{"model":"<id from services/models>","defaultSystemPrompt":"Summarize the text in two sentences."},
       "inputMappings":{"userPrompt":"data.currentItem.text"}},
      {"id":"acc","type":"merge","inputMappings":{"data":"data"}},
      {"id":"db","type":"postgresql","category":"destinations","config":{"table":"summaries"},"inputMappings":{"data":"data.data"}}
    ],
    "connections": [
      {"source":"in","target":"loop"},
      {"source":"loop","target":"llm","sourcePort":"continue"},
      {"source":"llm","target":"acc"},
      {"source":"acc","target":"db"}
    ]
  }' "$BASE/workflows/build" | jq -r '.data._id')
```

Rules the build enforces (it rejects the graph with an actionable error otherwise):
- `id` is your own reference, reused in `connections`.
- An edge leaves from one of the source node's declared outputs (`get_node_schema`
  lists them), and that output is the branch it runs on: a Loop body hangs off
  `"continue"`, a Map body off `"output"`; Conditional uses `"if"` / `"else"`;
  Switch-Case uses `"case_0"`.. (one per entry of `config.cases`, in order) and
  `"default"`.
- A Loop or Map body ends in a Loop Accumulator (`merge`) that receives the body's
  last node; the workflow continues from the accumulator. The loop returns there
  on its own: never connect the Loop or Map itself to the accumulator (on the
  canvas an iterator has one output handle, its body). The builder canvas
  frames exactly that body.
- The loop ends at the FIRST Loop Accumulator its body reaches. Only a `merge`
  ends a loop: `aggregate`, `data-aggregator`, `merge-data`, `consensus` and
  `priority-queue` are ordinary steps, so put one after the accumulator to work
  on every item's result (`inputMappings: {"data": "data.data"}`). Every body
  path that reaches an accumulator reaches the same one (validation names them
  otherwise); a branch inside the body rejoins at a plain step, never at a
  merge; a nested loop ends at its own accumulator and the outer body goes on.
- To spread a loop's items over pods, set its `config.scaling`:
  `{"enabled": true, "maxPods": 3, "targetItemsPerPod": 50, "maxWorkers": 4, "retryAttempts": 2}`.
  Pods = ceil(items / `targetItemsPerPod`), at most `maxPods` (default 10, counts
  the workflow's own pod); `maxWorkers` is threads per pod, the workflow's own pod included (default 10);
  `retryAttempts` is optional. Worker pods are sized to the largest resources of
  the loop body's nodes. A map runs in the workflow's pod only: its concurrency is
  its own `config.maxWorkers` (default 10), `config.inputArrayPath` is the path
  to the array in its mapped inputs (`items`, or e.g. `data.rows` with `data`
  mapped), and `config.maxItems` keeps the first N (0 = all).
- A Goal Loop (and a While Loop) body hangs off `"continue"` and ends in an
  accumulator, where the loop returns on its own once it ends; never connect the
  loop itself to the accumulator.
- Parallel Branch runs the branches wired from its `"output"` at the same time
  (`config.maxWorkers`, default 10); a node every branch feeds (e.g. a merge with
  `inputMappings: {"data": "data"}`) is their join and runs after them. A branch
  cannot hold a Loop or Map.
- Retry re-runs the one node wired into its input until it succeeds
  (`config.maxRetries`, `retryDelay`, `backoffType`); wire the next step from
  `"success"` and the failure path from `"failed"`. That node's failure does not
  stop the run. Wait holds the run (`config.mode` `delay` + `duration` seconds,
  or `until` + `untilTime`). Stop and Error always stops the run.
- An **ambiguous** type (source-and-destination connectors) must set `category`
  (`"sources"` to read, `"destinations"` to write), or both nodes resolve to the
  same one and the write silently never happens.
- `inputMappings` paths are relative to the data arriving at the node (a webhook
  payload arrives under `data.body.<field>`); a wrong path yields empty output on
  a green run, so verify with a real execution.
- **Every workflow starts at a trigger node, a test run too**: a graph without
  one cannot run. For a workflow run on request use `webhook`; there is no
  "manual" trigger.
- The run's inputs (a webhook's request, an app's or REST call's `triggerInputs`)
  reach the trigger node, which outputs them. Every node also gets the run's own
  parameters, without the request's headers and signature, at
  `inputs.workflow_inputs` (mapping path `$root.<path>`); never as loose inputs.
- `continueOnError` is a node parameter in its config (`PATCH` the node; the Loop
  shows it as Continue on Iteration Error). A node whose required input is
  missing or empty FAILS ("required input missing: <name>"); only a node on a
  conditional branch that did not run is skipped.
- Any node may carry `retryPolicy` in its config: `{"maxRetries": 0-10 (required),
  "retryDelay": seconds (default 1), "backoffType": "fixed"|"linear"|"exponential"
  (default exponential)}`. Its step is re-run on a TRANSIENT failure only (a timeout,
  a connection error, HTTP 429/502/503/504; a custom node's raised exception is
  judged the same way), never on a permanent one (the node's own error result, bad
  input). Prefer it to a Retry node for one flaky call.
- To call a Strongly app on this platform, use the REST API node (`api`), or the
  API Caller tool (`api-caller`, an agent's), with
  `config.target: "app"`, `appId` (the app's id) and `appPath` (or map the
  `appPath` input). It calls the app through the platform's app proxy as the run's owner (the
  app gets their `X-Strongly-User-Token`); no auth settings. An External URL on
  an app's browser address (`<platform>/api/proxy/...`, or
  `<slug>.<apps domain>/...`) is refused: use the app target.
- To fetch a binary file (image, PDF, ZIP) and store it in S3 unchanged: API
  Caller 1.1.0+ returns a non-text response as `body` base64-encoded with
  `bodyEncoding: "base64"`, `contentType` and `sizeBytes`; feed the Amazon S3
  destination (`s3`, 1.2.0+) `inputMappings` `{"contentBase64": "data.body",
  "contentType": "data.contentType"}` plus a `filename` (and `prefix`). It
  writes the decoded bytes with that ContentType; invalid base64 fails.
- A node's resources are `config.resourcesOverride` `{cpu, memory, gpu, gpuType,
  disk}` (the Resources tab; memory/disk in Mi/Gi); unset fields use the
  definition's defaults.
- Give each config field the shape its schema type saves: `tags`/`multiselect`
  a list of strings, `fieldBuilder`/`array` a list of objects (Data Aggregator
  `operations`, Notification `channels`), `keyValue`/`object`/`json` an object
  (API Caller `defaultHeaders`). A `code` field with `language: json` (Edit
  Fields `jsonData`, a Mongo filter) is JSON text, so `$`-prefixed keys are
  kept. For `json`/`object` fields JSON text is also parsed before the node
  runs; text that is not valid JSON fails the node naming the field.
- There is **no `{{ }}` templating** in node configs or mappings: data reaches a node
  only through `inputMappings` paths into its directly connected upstream node's
  output. A loop body node reads the current item at `data.currentItem`; the node
  after a Loop Accumulator reads the collected array at `data.data` (count at
  `data.count`). Only a few nodes substitute `{{name}}` inside their own template
  fields (Send Email, Notification, Exchange, PDF Generator, String Transform).
- A node that connects to a database, queue or store takes the connection only by id:
  `dataSourceId` (a data source), or, for the platform's add-on types (PostgreSQL,
  MySQL, MongoDB, Redis, Neo4j, Milvus, RabbitMQ, Greenplum, SurrealDB, Kafka, MQTT;
  a DuckDB add-on is picked in the PostgreSQL source and destination),
  `connectionType` `addon` + `addonId` or `datasource` + `dataSourceId`. The run
  receives it through STRONGLY_SERVICES; a node never takes a host or password. An
  unset `connectionType` runs as the default its definition shows.

Pass `"workflowType": "streaming"` to build a streaming graph (see section 6).

### How runs execute
- A **draft** run (workflow not deployed) runs on the caller's own worker pool: 2
  pre-warmed workers while they are in the builder, one worker per run, removed
  after it. A run needing more than 1 vCPU / 1 GB, or reaching data sources or
  add-ons, gets a worker started for it (allow up to a minute). Deployed runs use
  the deployment. One in-flight run per workflow unless its concurrency is raised.
- Every scale-to-zero model a workflow selects (AI Gateway and registry models in
  its nodes) is woken, all together, when any of its runs starts (draft or deployed).
- An unscaled (sequential) loop's trace is one `LOOP` span for the whole loop;
  its control passes sit under it and each item's body spans under that item's
  `ITERATION` span ("Iteration N", failed when the item errored). Each body
  step has a span per iteration with its whole input and output, naming the
  iteration in `metadata.iteration` (0-based) and its loop in
  `metadata.loop_node_id` (a map's items the same way). A node span starts
  when the node does (its code load included). Which spans a run records is
  the workflow's tracing level (`settings.spanLevel`): at `error` only failed
  steps and the loops' own spans are recorded. At `off` spans and node
  payloads are not kept; only the workflow's result is stored: the run's
  `outputs` holds each end node's output (a node no connection leaves) and,
  for every other step, an `outputWithheld: true` entry with its success,
  branch, item counts and error class. At `error` the same, plus each failed
  step's whole output. A failed run at `off`/`error` cannot be resumed.
- Loop Pod Scaling works in draft and deployed runs alike; the trace has a
  `DISTRIBUTED` span for the loop (at every tracing level but off), every body
  span is drawn under it by worker pod and item, and the accumulator collects
  every item. A body span's `mapped_input` is what the item received (its
  mappings and `data.currentItem`), never the node's settings; its
  `_metadata.loops` carries the loop's `currentIteration`/`totalIterations`
  as in an unscaled loop. Each node span has `duration_ms` (wall time) and
  `cpu_ms` (the node's own CPU, its sandbox's included), and a body span
  `metadata.concurrent_items` (items its pod ran at once). A worker pod runs
  `maxWorkers` items as threads on the pod's CPU: CPU-bound items (PDF
  parsing) gain nothing from more threads, only from more CPU or more pods.
- Node data is cached in three tiers (memory for items up to 100 KB, pod disk up to
  10 MB, object storage for everything, shared across pods). Nothing to configure.
  A run's cache is deleted 24 h after it ends, except the newest finished run of
  each workflow (kept for resume).
- Built-in nodes log **metrics** with `log_metric` (judge scores, `rows_affected`,
  item counts, an LLM call's `response_time_ms`): each span's `metrics` in
  `/workflows/-/executions/:id/spans`, at the level the node gave. Nothing else is
  a metric. A run's tokens are the AI Gateway's:
  `GET /workflows/-/executions/:id/ai-usage` (requests, input/output/total
  tokens, per model; beside `inputTokens`, `cachedInputTokens` and
  `cacheCreationInputTokens`, the input tokens read from and written to the
  vendor's prompt cache, `null` when no call reported one).

### Create or edit incrementally

| Method | Path | Purpose |
|---|---|---|
| POST | `/workflows` | Create (only `name` required; `description`, `status`, `workflowType`, `nodes`, `connections`, `tags`, `settings`) |
| GET | `/workflows` | List (`q`, `status`, `tag`, `limit`, `cursor`); summaries only (no graph, settings, scopes or versions: `GET /workflows/:id` for those); an agent's (mode agent) has `agentStatus`; templates and archived workflows are not listed |
| GET | `/workflows/stats` | Workflow counts, templates not counted: by state (total / active / paused / draft; an agent is active while it runs) and by kind (batch / streaming / agents, adding up to total) |
| GET | `/workflows/:id` | Full detail including all nodes and connections |
| PATCH | `/workflows/:id` | Partial update (`name`, `description`, `status`, `tags`, `settings`, `deploymentEnvironmentId`, `environmentVariables`, `secretInputsProvider` `{appId, path}` or `null`) |
| GET | `/workflows/:id/secrets` | The workflow's secrets: `[{name, setAt, setBy}]`, never a value |
| PUT | `/workflows/:id/secrets/:name` | Set or replace a secret: `{"value"}` -> `{name, setAt, setBy}` |
| DELETE | `/workflows/:id/secrets/:name` | Remove a secret -> `{name, removed: true}` |
| DELETE | `/workflows/:id` | Delete (409 if deployed or running: undeploy and stop first). An agent's workflow is deleted as the agent (`DELETE /agents/:id`) |
| POST | `/workflows/:id/duplicate` | Copy the workflow; returns the copy |
| POST | `/workflows/:id/nodes` | Add one node (`nodeType` required; `label`, `config`, `position`). It must be of the workflow's kind: batch nodes in a batch workflow, streaming nodes in a streaming one (a node for both fits either); another is refused (400) |
| GET | `/workflows/:id/nodes` | List nodes with inbound/outbound connection counts |
| PATCH | `/workflows/:workflowId/nodes/:id` | Set a node's `config` / `label`: `config` keys you send replace those keys whole, a key sent as `null` is removed, the rest stay |
| DELETE | `/workflows/:workflowId/nodes/:id` | Remove a node and its connections (`204`) |
| PUT | `/workflows/:workflowId/nodes/:id/input-mappings` | Set `inputMappings` (`{ targetField: "data.sourceField" }`), saved to `node.data.inputMappings`, the one place the builder and the run read them (`GET /workflows/:id` shows them there) |
| PUT | `/workflows/:workflowId/nodes/:id/passthrough-values` | Set `passThroughValues` (`values`: `{outputKey: "inputName"}`, saved to `node.config`): copies the node's input `inputName` (one of its `inputMappings` keys, so map it first) into its output as `data.<outputKey>` |
| POST | `/workflows/:id/connections` | Connect nodes (`sourceNodeId`, `targetNodeId`, `sourcePort`, `targetPort`; agent nodes use `targetPort` `"ai"` or `"tools"`; in a streaming workflow the connection that leads back, such as a tool's result to its agent, takes `feedback: true` with `maxIterations`, the most times one frame may pass it) |
| DELETE | `/workflows/:workflowId/connections/:id` | Remove a connection (`204`; use a REAL id from `GET /workflows/:id`; never invent one) |
| POST | `/workflows/:id/arrange` | Auto-arrange nodes left-to-right |

Start a workflow from a template of the template library instead of from scratch
(see "Templates" below). Sharing:
`GET·PATCH /workflows/:id/permissions` (owner, members, `visibility`),
`POST /workflows/:id/permissions/members` `{ userId, role }`,
`DELETE /workflows/:workflowId/permissions/members/:userId`. An agent
(`mode: 'agent'`) is never shared: those calls refuse it (409), and only its owner
(and admins) reach it.
Versions: `GET·POST /workflows/:id/versions` (a commit takes a `message`; the
platform assigns the integer `versionNumber`), `GET /workflows/:workflowId/versions/:id`
(one version plus its full `.strongly.json` definition), and
`POST /workflows/:workflowId/versions/:id/deploy` to roll back or promote a saved
version as the live deployment (202; poll status), and
`POST /workflows/:workflowId/versions/:id/restore` to make a draft's working copy that
version's content (edits since the latest version are saved as a version first; answers
`{restoredFrom, versionNumber}`; 409 when deployed or when there is nothing to restore).

Test cases (what the workflow must do, written before building and scored after every
change; kept beside the workflow, never in it; only callers who may edit it reach them):
`GET·POST /workflows/:id/test-cases` (`{ name, mustContain: [texts], source, input? }`;
`source` `{ type: "run", executionId }` copies a past run's trigger inputs, or
`{ type: "invented" }` with `input`), `GET·PATCH·DELETE /workflows/:workflowId/test-cases/:id`
(a change clears `lastResult`), and `POST /workflows/:workflowId/test-cases/:id/score`
`{ executionId }`: run the workflow with the case's input, wait for the run to end, then score
it. Every `mustContain` text is looked for in the run's output (judge `contains`: case and
spacing ignored, no model); answers `{ testCase (with lastResult), previousResult }`. A run of
another input is 400, a run still going 409.

---

## 3. Validate before deploying

Two complementary checks. Run **both**; `valid: false` or a structural error means
deploy would fail.

```bash
curl -s -X POST "${auth[@]}" "$BASE/workflows/$WID/validate"          | jq '.data'  # control-flow / loop wiring
curl -s -X POST "${auth[@]}" "$BASE/workflows/$WID/structure-check" | jq '.data'  # broken/disconnected/missing-trigger
```

| Method | Path | Purpose |
|---|---|---|
| POST | `/workflows/:id/validate` | Control-flow and loop wiring; returns errors with messages, suggestions, machine-readable fixes |
| GET | `/workflows/:id/structure-check` | Structural checks: broken connections, disconnected nodes, missing trigger, unconfigured service nodes |

---

## 4. Run (batch) and poll to a real result

`POST /workflows/:id/execute` test-runs a draft (runs are for drafts: a deployed
workflow runs only when its triggers fire, so a hand-started run of one is refused,
409; undeploy to test a change). A deployed workflow whose trigger is a REST API
trigger is called on the same route with `"triggerType": "rest-api"` in the body; a
run past the runs it takes at once is refused `429` and not started (send it again
once a run ends; a run frees its place as soon as its last step completes). It answers
at once with `executionId` and `status` (it never waits for the run); read the run's
result from its state (`/progress` below) and reach a terminal state before claiming anything.

A value the run needs but nobody may keep (a password the user gives for this run,
an archive's passwords) goes in `secretInputs` (name -> string), never in
`triggerInputs`: each reaches the run's code as an environment variable of its name
(`os.environ["ARCHIVE_PASSWORDS"]`; a node setting that names a secret, like File
Extractor's `passwordsSecret`, takes the name), for that run's processes only, in a
draft run and in a deployed workflow's always-running worker alike (concurrent runs
never see each other's). It is never stored: it travels only in the request that hands
the run to its worker, which holds it in memory until the run ends; never logged, in a
span or returned (the run keeps the names only). The workers a loop running Across
Workers starts are not given it (an item there that names one fails, naming it); a deployed workflow that
runs on its schedule only refuses it (422: use a workflow secret). A name must not be a
workflow variable, a workflow secret or a platform name (400). Such a run cannot be
resumed. Its dead letter (below) keeps the names only: to retry it, register the app
that starts the runs as the workflow's secret-input provider
(`PATCH /workflows/:id {"secretInputsProvider": {"appId": "<app>", "path": "/internal/..."}}`,
an app you may edit; `null` removes it; allowed on a deployed workflow). A retry POSTs
`{workflowId, executionId, deadLetterId, triggerInputs, secretInputNames}` to the app's
path as the person who started the run (X-Strongly-User-Token) and takes
`{"secretInputs": {NAME: value}}` with exactly those names; without a provider, or
with any other answer, the retry is refused. A value the workflow needs on every run
is a workflow secret (`PUT /workflows/:id/secrets/:name`) instead.

Dead letters: every run that could not be submitted, or that started and then failed
(its node retries spent, its worker lost), is kept as ONE dead letter: its inputs,
its secret inputs' names, the node that failed (`error.nodeId`, `error.nodeName`)
and the error. It is retried automatically with backoff (`settings.retryAttempts`,
default 3) as the person who started it; a retry that fails again reopens the same
letter (`lastFailedExecutionId`). A sub-workflow's run, a dry run and a stopped run
are not kept.

```bash
# Trigger. triggerInputs matches the trigger payload; for a webhook/rest-api
# trigger a flat body is auto-wrapped, and the payload lands under data.body.
EID=$(curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' \
  -d '{"triggerInputs":{"records":[{"id":1,"text":"hello"}]}}' \
  "$BASE/workflows/$WID/execute" | jq -r '.data.executionId')

# Read the run's state (it answers at once, never waits). On completion it
# returns every node's output + a nextAction hint.
curl -s "${auth[@]}" "$BASE/workflows/-/executions/$EID/progress" | jq '.data'
# -> repeat while .status is "pending" or "running"; it ends completed |
#    completed_with_gaps | partial_success | failed | stopped | cancelled.
#    A node that failed under continueOnError, or a loop/map whose items partly
#    failed, ends partial_success; a loop whose items all failed ends failed.
#    error_message names each: "Score failed: ValueError ...; loop: 6 of 12 items failed".
#    Its node counts are the run's own (top-level nodes, as the Runs table shows
#    them): a loop that failed items counts as a failed node. GET
#    /workflows/-/executions/$EID names each in .data.failedNodes: the loop with
#    failedItems/totalItems, and the node inside it that failed its items with
#    its errorMessage and loopNodeId.

# On completion, read the full per-node outputs and VERIFY they are non-empty.
curl -s "${auth[@]}" "$BASE/workflows/-/executions/$EID" | jq '.data.outputs'

# On failure, read the per-node error (error_message is on the failed span).
# Spans are a cursor-paged list, oldest first: meta.total counts them, and
# meta.nextCursor (as ?cursor=) reaches the next page.
curl -s "${auth[@]}" "$BASE/workflows/-/executions/$EID/spans?status=failed" | jq '.data'
```

A workflow runs as many executions at once as its `maxConcurrentExecutions` (default 1);
one more returns `429 concurrency-limit` with `inFlight` (the runs holding its places). It
was not started: retry once one ends. A run frees its place as soon as its last step
completes, while it still writes its end. A draft test run you no longer need can be
cancelled (`POST /workflows/-/executions/:id/cancel`).

### A run waiting for a person

Wait for Input, Human Feedback and Human Checkpoint keep a run `running` until
someone answers. `GET /workflows/-/executions/:id/human-requests` lists each pending request
with `type`, `requestId`, `nodeId` and what it asks. Answer with
`POST /workflows/-/executions/:executionId/human-requests/:id/respond` `{data}`: `input` takes any JSON
(matching the node's input schema when set); `feedback` takes text, a rating
from 1 to `ratingScale`, one of `choices`, or a form object; `checkpoint` takes
`{"decision": "approved" | "rejected", "message", "input"}` and only from an
approver when `approvers` are set. Never decide a checkpoint for the user.
In the builder the same requests show in the **Waiting for you** panel.

### Execution endpoints

| Method | Path | Purpose |
|---|---|---|
| POST | `/workflows/:id/execute` | Test-run a draft with `triggerInputs` (and `secretInputs` for this run only); returns `{executionId, status, outputs, invocation?}`. A deployed workflow: 409 |
| GET | `/workflows/-/executions` | List runs (`q` on the trigger type, error message or an agent run's transcript; `status`, `triggerType`, `since`, `until`, `limit`, `cursor`); one workflow's runs are `/workflows/:id/executions` |
| GET | `/workflows/:id/executions/stats` | One workflow's runs counted with the list's search and filters: `total`, `byStatus`, `byTriggerType` |
| GET | `/workflows/-/executions/:id` | Full execution: definition + per-node `outputs` |
| GET | `/workflows/-/executions/:id/progress` | Status + progress; **settles** the run and returns the outputs preview on completion |
| GET | `/workflows/-/executions/:id/spans` | Every span, oldest first, cursor-paged (a loop step once per iteration: `metadata.iteration`); read `error_message` here on failure (`nodeId`, `name`, `status`, `slim`, `limit`, `cursor`) |
| GET | `/workflows/-/executions/:id/logs` | The run's log, newest first, paged in one order: its nodes' lines and every warning and error (`includePlatform=true` adds the platform's own lines, counted in `meta.platformLines`; `level`, `podName`: the lines one pod wrote, `q`: text in the message or metadata, `limit`, `cursor`; any other parameter is a `400`); each line's `spanId` names the node run that logged it |
| GET | `/workflows/-/executions/:id/log-stream` | Follow the run's log live, oldest first, until it ends (Server-Sent Events; `Last-Event-ID` resumes; `lines`, `since`, `includePlatform`; ends `finished`); see apps.md |
| GET | `/workflows/-/executions/:id/ai-usage` | The run's AI Gateway usage: requests and input/output/total tokens, in all and per model (the run's one token figure) |
| GET | `/workflows/-/executions/:id/browser-sessions` | The run's browser sessions, oldest first: one per item a Web Agent ran (`nodeId`, `item`, `task`, `status` running/ended/failed, and once ended `steps`, `scriptSteps`, `withheldSteps`, `hasFinalScreenshot`; a replay's `replay`: `fromSession`, `scriptSteps`, `replayedSteps`, `repairedFromStep`, `reason`). An agent's run is an execution too: its `web_agent` calls' sessions are listed under its execution id |
| GET | `/workflows/-/executions/:executionId/browser-sessions/:id` | One session |
| GET | `/workflows/-/executions/:executionId/browser-sessions/:id/script` | An ended session's script (`strongly.web-agent.script/1`): each step that ran to its end, its code and the page it left; the run's folder as `{{ output_dir }}`, secrets only by name (`os.environ["NAME"]`) |
| GET | `/workflows/-/executions/:executionId/browser-sessions/:id/screenshot` | PNG bytes: the window after the newest step while the agent works (`which=latest`, default), or after its last step (`which=final`) |
| POST | `/workflows/-/executions/:id/stop` | Graceful stop (only when `running`) |
| POST | `/workflows/-/executions/:id/cancel` | Hard-cancel any non-terminal run; idempotent |
| POST | `/workflows/-/executions/:id/resume` | Resume a failed run from its checkpoint (workflow saves checkpoints): finished nodes reused, failed node and the rest run again; no body |
| GET | `/workflows/-/executions/:id/human-requests` | Discover what a running run waits on from a person (Wait for Input, Human Feedback, Human Checkpoint) |
| POST | `/workflows/-/executions/:executionId/human-requests/:id/respond` | Answer one; the answer's `data` is shaped by the request type (see above) |
| POST | `/workflows/-/executions/:executionId/human-requests/:id/notify` | Send a waiting request's notification again |
| GET | `/workflows/:workflowId/dead-letters` | Runs that could not be submitted or started and failed (dead letters) of a workflow, or of every workflow with `-`; `status` filters (`pending`, `retrying`, `resolved`, `exhausted`, `discarded`) |
| GET | `/workflows/-/dead-letters/:id` | One dead letter |
| POST | `/workflows/-/dead-letters/:id/retry` | Retry it now, as you |
| POST | `/workflows/-/dead-letters/:id/discard` | Give up on it (`notes`) |

Replay: give the Web Agent node (or an agent's `web_agent` call) `replaySession` = `{executionId, sessionId}` (the `browserSession` a run returned) or `replayScript` = a script: its steps run again without the model, each checked against its recording (ran to its end, left the page where it did); the model then answers from what they read. The first step that no longer does what it did hands the task to the model from there; the session records it (`replay.repairedFromStep`, `replay.reason`) and keeps the repaired script.

---

## 5. Deploy and operate (batch)

Deploy is **async**: it returns `202`, then the deployment takes ~30s to a
few minutes. Poll status; gate readiness on `health.replicas.ready >= 1`.

```bash
curl -s -X POST "${auth[@]}" "$BASE/workflows/$WID/deploy"    # 202 Accepted

# Poll: deploymentStatus queued -> deploying -> active | failed.
curl -s "${auth[@]}" "$BASE/workflows/$WID/status" | jq '.data'
```

The `status` response carries an **`invocation`** block once a trigger exists:
after a successful deploy, relay `invocation.url`, the auth mode(s), and the exact
signing header to the user, so they can actually call their workflow. For a webhook
whose `secretConfigured` is false, set `config.secret` first or callers get a 401.
A webhook with a Respond to Webhook node answers the caller with that node's
status, headers and body once it runs (the request waits); without one it
answers `{success, executionId}` at once. A workflow has one webhook address and
so one webhook trigger (validate and deploy refuse a second): route several kinds of
request with a Conditional or Switch-Case node on the body. A Sub-Workflow node's child run has
trigger `sub-workflow` and records its parent (`parentExecutionId` on
`POST /workflows/:id/execute`).
A generic webhook signs `X-Webhook-Signature: sha256=<hex HMAC of the raw body>`;
with `config.requireTimestamp` on, the caller also sends `X-Webhook-Timestamp`
(Unix seconds) and signs `"<timestamp>.<raw body>"`, and a timestamp more than
`config.maxTimestampAge` seconds either side of now is refused (401).
`config.provider` is also `slack`, `github`, `stripe`, `zoom`, `hubspot`, `shopify`,
`twilio` or `microsoft-graph`: `config.secret` is then that service's signing secret
(Zoom secret token, HubSpot or Shopify app client secret, Twilio auth token, or the
`clientState` set on a Microsoft Graph subscription), and the `invocation` block's
`signatureHeader` says what it signs. Slack `url_verification`, Zoom
`endpoint.url_validation` and Microsoft Graph `validationToken` checks are answered by
the platform (no run), so deploy before adding the URL in the service. Twilio posts a
form (the run's `data.body` is its fields). `config.dedupeDeliveries` (default on for
GitHub, Stripe, Slack, Shopify, Twilio): a resent delivery gets the first delivery's run.
To have an agent answer Slack: Webhook (slack, events `app_mention`) -> Agent Trigger
(`message` from `data.parsed_data.text`) -> Slack `sendMessage` (`channel` from
`parsed_data.channel_id`, `thread_ts` from `parsed_data.thread_ts`).
A **Form** trigger's block gives its public URL (`POST /api/v1/forms/<id>`, no auth,
multipart or JSON) and `captcha`: with CAPTCHA on, `config.captchaSecretKey` must be
set or every submission is refused. A refused submission tells the submitter only
"busy" (409), "not accepting submissions" (402) or "Submission failed". A **Schedule** trigger's block gives the
schedule as it runs (`cron`, `dailyTime` or `intervalMinutes`, plus `timezone`);
it runs only while deployed, and undeploying stops it. **Email**, **RSS** and **File**
triggers poll: the deployed workflow checks the mailbox / feed / S3 location every
`config.pollInterval` minutes (same even intervals; default 15) and runs with only
what is new; their block gives `pollIntervalMinutes` and no URL. A **Queue** trigger
consumes its SQS / RabbitMQ / Kafka queue (`config.connectionType` `datasource` +
`dataSourceId`, or `addon` + `addonId` for a RabbitMQ or Kafka add-on; `config.queue` for RabbitMQ/Kafka) and runs once
per message, up to `maxConcurrentExecutions` (1-10, default 1, set with `PATCH
/workflows/:id`); its lifecycle must be `always-on` or `scheduled-window`. Put messages on
the queue itself (an sqs-dest / rabbitmq-dest / kafka-dest node), not through the API.

| Method | Path | Purpose |
|---|---|---|
| POST | `/workflows/:id/deploy` | Deploy to production (202; poll status). Body optional: `environmentId`, `cpu`/`memory`/`disk`, `gpu`/`gpuType`, `useSpot` (the deployed worker on spot capacity) + `spotFallback` (default true: on-demand when no spot is free); a redeploy keeps the last spot choice. `autoscaling` `{minReplicas, maxReplicas, executionsPerReplica}` (each 1-50): pods added for runs that find no room, idle ones given back (never a busy one); run limit becomes maxReplicas x executionsPerReplica; `null` = one pod (10 runs at once); omitted keeps the last; refused for schedule-only workflows |
| GET | `/workflows/:id/status` | Deployment status, pod/replica health, and the `invocation` block. `newVersionError` after a deploy over a deployed version: why the new one did not start; the version before it goes on (`null` otherwise) |
| POST | `/workflows/:id/stop` | Scale to zero, $0 cost, deployment preserved (202) |
| POST | `/workflows/:id/start` | Scale a stopped workflow back up (202; `replicas`) |
| POST | `/workflows/:id/undeploy` | Tear down the pod, or the schedule. This is how a scheduled workflow is stopped (`/stop` answers 409: it has no pod to scale) |
| PATCH | `/workflows/:id` | Set the workflow `status` (`draft`, `active`, `paused`), with any other field |
| GET · PUT | `/workflows/:id/lifecycle` | Get / set the lifecycle policy (`always-on`, `idle-shutdown`, `on-demand`, `scheduled-window`; PUT takes `type`, `idleTimeoutMinutes`, `schedule`) |
| GET | `/workflows/:id/logs` | Recent worker pod logs (`lines`, `container`) |
| GET | `/workflows/:id/metrics` | Aggregated run metrics (`window` = `1h`/`24h`/`7d`/`30d`) |
| GET | `/workflows/:id/time-series` | Runs over time by outcome (`completed`, `partial`, `failed`, `cancelled`, `running` add up to `runs`) with mean, shortest and longest duration; `window` `24h` (hourly) or `7d`/`30d` (daily) |

To delete: undeploy, stop any running execution, then `DELETE /workflows/:id`.

### The code node

Type `code`. Config: `mode` (required) and `code` (Python). With
`runOnceForAllItems` the body runs once and reads `items`, every input item
(`item` is the first); with `runOnceForEachItem` it runs once per item and reads
`item` and its `index` (there is no `items`). It assigns its output to `result`.
The items are the list mapped to the node's `items` input (`inputMappings`:
`{"items": "data.rows"}`); with nothing mapped, the whole input is one item.

**No imports work, `import json` included**: any `import` fails the run, and
nothing refuses it when the workflow is saved or validated. Already there:
`json`, `re`, `datetime` (the class: `datetime.utcnow()`), `os.environ` (the
workflow's environment variables and secrets, nothing else of `os`),
`metric(name, value, unit)`, and Python's basic built-ins and exception classes.
No files, no network: to call a web address, use a REST API node (type `api`,
category sources) and connect it to the code node.

```json
{"mode": "runOnceForAllItems",
 "code": "result = [{'id': t['id'], 'title': t['title'].strip()} for t in items if t.get('open')]"}
```

### Environment variables (batch)

A batch workflow has its own environment variables, for the code its author
supplies: custom nodes and the code node read them with `os.environ`. Use them
for a key or setting that code needs; an add-on's or data source's credentials
reach a node through STRONGLY_SERVICES when its config names it, not here.

```bash
# Patched name by name (JSON Merge Patch of the map): a string sets a name,
# null removes it, names left out are kept; "environmentVariables": null
# removes them all. Allowed on a DEPLOYED workflow: its worker rolls with the
# change (a new worker starts with it before the old one goes, no downtime).
curl -s -X PATCH "${auth[@]}" -H 'Content-Type: application/json' \
  -d '{"environmentVariables": {"REGION": "eu-west", "OLD_SETTING": null}}' \
  "$BASE/workflows/$WID" | jq '.data.environmentVariables'
```

Values are strings. A name the sandbox sets (`PATH`, `HOME`, `PYTHONPATH`,
`WORKFLOW_ID`, `EXECUTION_ID`, `NODE_ID`, ...) and `STRONGLY_API_KEY` are refused
(400); a streaming workflow or an agent takes none. A draft run gets them as they
are when it starts. They are not part of a version (a restore keeps the current
ones), `GET /workflows` lists omit them, and a duplicate, clone, template or export
carries the names with empty values, never a value. `POST /workflows`
and `POST /workflows/build` take `environmentVariables` too, checked the same
way. SDK: `client.workflows.update(wid, environment_variables={"REGION": "eu-west"})`
(and `environment_variables=` on `create` and `build`).

### Secrets (batch, write-only)

A password or API key the workflow's code needs is a secret, not an
environment variable (those are plain text in the workflow and its run). A
secret is stored encrypted, NEVER returned by any call (get, list, export,
copies, versions, logs, spans), and given to every run (draft and deployed) as
an environment variable of the same name: `os.environ["SITE_LOGIN"]`.

Which code gets them (environment variables, secrets and a run's `secretInputs`
alike): every node's code - the code node, custom nodes, every other catalog
node - except two tools that run code a model writes. The Code Interpreter
tool's code gets none of them. The Web Agent (1.13.0 and later) gets only the
names its task names, written exactly as the name ("sign in with the password
in SITE_LOGIN"; a replayed script gets the names its steps name); a name
its task does not name is not given, an older Web Agent gets none, and its
logs show only the names it was given.

```bash
# Set or replace (editors; an app calling as its owner too). A deployed
# workflow's worker rolls with it, no undeploy.
curl -s -X PUT "${auth[@]}" -H 'Content-Type: application/json' \
  -d '{"value": "the-password"}' "$BASE/workflows/$WID/secrets/SITE_LOGIN"
# -> {"data": {"name": "SITE_LOGIN", "setAt": "...", "setBy": "..."}}
curl -s "${auth[@]}" "$BASE/workflows/$WID/secrets" | jq '.data'   # names only (readers too)
curl -s -X DELETE "${auth[@]}" "$BASE/workflows/$WID/secrets/SITE_LOGIN"
# -> {"data": {"name": "SITE_LOGIN", "removed": true}}
```

Names: an env var name; never `STRONGLY_*`, a sandbox name (`PATH`, `HOME`,
`WORKFLOW_ID`, ...) or one of the workflow's `environmentVariables` (and a
variable named as a secret is refused too) -> 400. A copy (duplicate,
template, import via the export's `secretNames`) keeps the names with
`setAt: null`: set them on the copy. Never print or log a secret's value in
node code. SDK: `client.workflows.set_secret(wid, "SITE_LOGIN", value)`,
`list_secrets(wid)`, `delete_secret(wid, name)`. STAN: `set_workflow_secret`,
`list_workflow_secrets`, `delete_workflow_secret`.

### Read a knowledge base in a run

The `knowledge-search` node reads a knowledge base (Library > Knowledge); no agent,
vector database or embedding step is needed. Config: `knowledgeBaseSource` (`picked`,
the default, or `input`: each run's `knowledge_base_id`), `knowledgeBaseId`,
`operation` and `maxResults` (per question, 1-200, default 10). Input `query` is one
question or a list of them.

- `operation: "search"`: the best matching passages for each question.
- `operation: "read"`: every section, for a question about the whole knowledge base
  (every clause, all, how many). Charged as model use.

Map its `context` (the questions with their passages and sources, as text) into the
next `llm` node's prompt. `results` is the same as data, `unanswered` lists the
questions nothing was found for, and `complete` is `false` when `not_included` names
documents or sections that were not read. The `knowledge-document` node writes
documents into a knowledge base; it reads nothing.

### Chain workflows and alert on run ends

When a run ends the platform emits `workflow.completed` (completed,
completed_with_gaps, partial_success) or `workflow.failed` (failed, error,
timeout); stopped and cancelled runs emit nothing. A **deployed** workflow whose
first node is an Event trigger (`event`) with `eventTypes: ["workflow.completed"]`
and `sourceWorkflowId: "<A>"` starts each time A's run completes, as its deployer
(who must be able to use A), with `event_data = {workflow_id, workflow_name,
execution_id, status, duration_ms, error_message, trigger_type}`. Drafts never
auto-run, and a workflow's own run never restarts it. Custom events:
`POST /workflows/events` `{event_type, event_data, source}`.

When a knowledge base document's indexing ends the platform emits
`knowledge.document.ready` or `knowledge.document.failed`. It starts every deployed
workflow of the base's organization whose Event trigger lists the type (`eventTypes`
or Custom Event Types) and whose deployer may use the base or added the document, as
that deployer, with `source: "knowledge"` and `event_data = {knowledge_base_id,
document_id, status, replacement?: true}` (`replacement: true` on failed: the
replacement the document waited for failed and it keeps its old content). No name or
failure text is in the event: read the document with
`GET /library/knowledge-bases/:knowledgeBaseId/documents/:id`.

A run an app started (the app's own request started it) emits `app.run.ended` when it
ends, however it ended (completed, failed, timeout, cancelled, stopped). It starts the
deployed workflows of the run's organization whose Event trigger lists it, deployed by
the app's owner (the user the app's own calls act as) who may use the run's workflow;
`sourceWorkflowId` narrows it to one workflow. `event_data = {app_id, workflow_id,
workflow_name, execution_id, status, duration_ms, error_message?, failed_nodes?:
[{node_id, node_type, node_name, error_message?, failed_items?, total_items?}],
trigger_type}`. An app learns its runs ended this way instead of checking them: its
own workflow with that Event trigger and a REST API node POSTing `data.event_data` to
the app.

To be told yourself, create an alert rule (in-app needs no credentials). A webhook
channel with `execution_completed` / `execution_failed` is a run's completion webhook;
an agent is a workflow, so its runs fire the rules of its id too:

```bash
curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' "$BASE/workflows/alert-rules" \
  -d '{"name":"A failed","workflowId":"'$WID'","condition":"execution_failed","channels":[{"type":"in_app","config":{}}]}'
curl -s "${auth[@]}" "$BASE/workflows/alerts?workflowId=$WID" | jq '.data'   # each alert + channel outcomes
```

| Method | Path | Purpose |
|---|---|---|
| POST | `/workflows/events` | Emit an event; starts the deployed workflows you may use whose Event trigger listens for it |
| GET · POST | `/workflows/alert-rules` | List (`workflowId`) / create alert rules: `condition` = execution_failed, execution_timeout, execution_completed, duration_exceeded (`conditionConfig.durationThresholdMs`), node_failed (`nodeTypes`), consecutive_failures (`failureCount`), dlq_threshold (`dlqCountThreshold`); `channels` = in_app, email (`emailAddresses`), slack (`slackWebhookUrl`), webhook (`webhookUrl`, `webhookHeaders`); `throttle` `{enabled, intervalMinutes}`. The Slack and webhook URLs and header values are write-only: a read shows them masked, and an update that sends the mask or leaves them out keeps the stored values |
| GET · PATCH · DELETE | `/workflows/alert-rules/:id` | Read / update (`isEnabled: false` pauses) / delete a rule |
| GET | `/workflows/alerts` | Alerts sent (`workflowId`, `ruleId`, `limit` <= 200) with each channel's outcome |

---

## 6. Streaming workflows (real-time sessions)

Streaming workflows (`workflowType: "streaming"`, e.g. a voice agent) run as a
long-lived **session**, not as a batch execution. Build them with the same node
tools (filter the catalog with `workflowType=streaming`; it includes the model
pickers `llm`, `embeddings`, `speech-to-text`, `text-to-speech` and
`streaming-realtime`), then use the streaming surface to deploy, start a
session, drive it, and inspect it.

Wiring rules (the graph is validated at save/deploy and at session start):

- **Named ports.** Every streaming node's ports are its `streaming_ports`
  (e.g. websocket-trigger `audio_out`/`text_out`/`control_out`, streaming-llm
  `request_in`/`response_out`, websocket-response `media_in`/`text_in`/...).
  Every frame connection sets BOTH `sourcePort` and `targetPort` to declared
  port names whose frame types intersect; read them from
  `GET /workflow-nodes/:id/schema` (`streaming_ports`). Routers
  (conditional, switch, llm-router, confidence-router, language-router,
  tool-router) emit on ports named in their config
  (`streaming_ports.dynamic_outputs`) plus `default`.
- **Models.** A node with an `ai` dependency (streaming-llm, streaming-stt,
  streaming-tts, turn-detection, translation, intent-classifier, eval judges,
  ...) has no model field. Add the matching picker node, set its
  `config.model` to a model id, and connect **picker -> node** with
  `sourcePort: "output"`, `targetPort: "ai"`. The streaming-realtime-agent's
  picker is `streaming-realtime`; streaming-embed's is `embeddings`;
  streaming-stt / speaker-diarization take `speech-to-text`; streaming-tts
  takes `text-to-speech`; everything chat-shaped takes `llm`.
- One trigger, at least one response, every required input and connector wired.
- **One of the user's agents in the session.** `streaming-ask-agent` sends what is said to a user agent
  and passes its answer on while it is written: turn-detection `turn_out` -> `turn_in`, trigger
  `text_out` -> `text_in`, `response_out` -> streaming-tts `response_in`. Config `agentId` (one of the
  user's own, started) and `answerWhen` (`every_turn`, or `when_asked`: silent until typed text asks).
  To only give an agent a voice, build no workflow: set its `voice` (agents.md).

```bash
# Deploy (202; poll the deployments list until status is "deployed").
# No idle end or session length cap unless set: add idleTimeoutSeconds /
# maxSessionDurationSeconds only when the user wants one.
curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' \
  -d '{"autoscaling":{"enabled":false}}' \
  "$BASE/streaming-workflows/$WID/deploy"
curl -s "${auth[@]}" "$BASE/streaming-workflows/$WID/deployments" | jq '.data[] | {status, ephemeral}'

# Start a session (mode "production" on the deployment, "draft" = saved
# definition on your own test worker; default: production when deployed).
# Returns sessionId + wsUrl + wsToken (+ publicWsUrl for in-platform callers).
SID=$(curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' \
  -d "{\"workflowId\":\"$WID\"}" "$BASE/streaming-sessions" | jq -r '.data.sessionId')

# Gate readiness on the live pod health before connecting the WS.
curl -s "${auth[@]}" "$BASE/streaming-sessions/$SID/status" | jq '.data.deployment.health.replicas'

# Inspect a session, then end it.
curl -s "${auth[@]}" "$BASE/streaming-sessions/$SID/transcript" | jq '.data'
curl -s -X DELETE "${auth[@]}" "$BASE/streaming-sessions/$SID"
```

| Method | Path | Purpose |
|---|---|---|
| GET | `/streaming-workflows` · `/streaming-workflows/:id` | List / get streaming workflows |
| POST | `/streaming-workflows/:id/deploy` | Deploy (202; validates the graph first; body `cpu`+`memory` (or neither: sized from the nodes), `disk`, `gpu` (string), `gpuType`, `useSpot` + `spotFallback` (spot capacity, as batch deploy), `idleTimeoutSeconds` 60-86400, `maxSessionDurationSeconds` 300-604800, `maxConcurrentSessions` 1-10000 (each a limit only when set: none by default; `null` removes one set before), `autoscaling` `{enabled, minReplicas 0-20, maxReplicas 1-50, targetSessionsPerPod 1-100, scaleDownCooldownSeconds 60-900}`; omitted settings keep the previous deploy's). On a workflow already deployed: live sessions finish on the version they began with, new ones get the new version |
| POST | `/streaming-workflows/:id/undeploy` | Tear down; return to draft. Live sessions end (socket closes 1001), transcript and recording kept |
| GET | `/streaming-workflows/:id/deployments` · `/sessions` | Deployments (`status` deploying / deployed / undeploying / undeployed / failed; `ephemeral: true` rows are builder test workers) / sessions for a workflow |
| POST | `/streaming-sessions` | Start a session (`workflowId` required, `mode` production / draft); returns `sessionId`, `wsUrl`, `wsToken` (and `publicWsUrl` when called from inside the platform) |
| POST | `/streaming-sessions/:id/refresh` | A fresh `wsToken` for a live session, from its current one (body `wsToken`); a session with no length cap starts with a short-lived token the client keeps fresh while the session is live. 409 `session_ended` / `workflow_undeployed` once it can no longer be used; answers like start |
| GET | `/streaming-sessions` · `/streaming-sessions/:id` | List / get sessions (a `failed` session's `failure_reason` says why: `deployment_failed` = its worker could never start, and the session fails at once instead of waiting in `pending`; the reason, in plain words, is in the last `state_history` entry) |
| GET | `/streaming-sessions/:id/status` | Live deployment readiness (gate on `deployment.health.replicas.ready >= 1`) |
| POST | `/streaming-sessions/:id/inject` | Inject a text message (`text` required, `role`) |
| DELETE | `/streaming-sessions/:id` | End the live session (its socket closes 1000 `session_ended`). A socket closed 1012 (`workflow_redeployed`, `pod_shutdown`): start a new session |
| GET | `/streaming-sessions/:id/transcript` · `/logs` · `/recordings` · `/errors` · `/handoffs` | Inspect a session; `errors` is the first stop when a voice session misbehaves |

---

## 7. Export / import

A workflow is portable as a single `.strongly.json` document (format `2.0`): its
name, description, trigger, nodes (each config with secret fields stripped and
your resource ids replaced by `$ref` dependency declarations), connections,
layout, and `environmentVariableNames` (the names of its environment variables,
never their values: the imported workflow has each with an empty value). It is
NOT a version's definition: for that, read `GET /workflows/:workflowId/versions/:id`
(section 2).

```bash
# Export: a read like any other ({data, meta}); data is the .strongly.json
# document, the same file the dashboard's Export downloads.
curl -s "${auth[@]}" "$BASE/workflows/$WID/export" | jq '.data' > workflow.strongly.json

# Import is two calls. FIRST (no resolvedDeps) VALIDATES and returns the
# dependencies it needs mapped (data sources, addons, models, custom nodes).
# It checks every node as the import does: an unknown node or a nodeVersion that
# is not published here is refused (400) with the import's own error, which
# lists the published versions.
curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' \
  -d "{\"exportData\": $(cat workflow.strongly.json)}" \
  "$BASE/workflows/import" | jq '.data'

# SECOND, with resolvedDeps ({"<refId>": "<resource id here>"} for each dependency
# the first call listed; {} when none) EXECUTES the import (201) and answers the
# new workflow. Import reads export format version 2.0 only (camelCase keys).
curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' \
  -d '{"exportData": {...}, "resolvedDeps": {...}}' "$BASE/workflows/import" | jq '.data'
```

| Method | Path | Purpose |
|---|---|---|
| GET | `/workflows/:id/export` | Export the workflow: `data` is its `.strongly.json` document |
| POST | `/workflows/import` | Import from `.strongly.json` (`exportData`; call once to validate + list dependencies, again with `resolvedDeps` to create the workflow) |

---

## Checklist
- [ ] Node types discovered from `/workflow-nodes` (searched, not hardcoded); ambiguous connectors given a `category`.
- [ ] Graph built with `/workflows/build` (nodes + connections in one call); `inputMappings` paths match the arriving data.
- [ ] `llm` nodes: real model id under `config.model`; downstream reads `data.response`.
- [ ] Both `validate` and `validate-structure` pass before deploy.
- [ ] Executed with real `triggerInputs` and **polled to a terminal state**; outputs verified non-empty; failures read from `/workflows/-/executions/:id/spans`.
- [ ] Deploy is 202 + poll `/workflows/:id/status` to `deploymentStatus: active` and `health.replicas.ready >= 1` before claiming success.
- [ ] Invocation URL, auth mode, and signing header relayed to the user; webhook `config.secret` set if a signed caller needs it.
- [ ] Streaming: deployed, session readiness gated on live pod health, session ended after testing.
- [ ] Cleanup: undeploy and stop before `DELETE`.

## Templates

Every instance has the platform's template library (`/library/templates`, scopes
`templates:read` / `templates:write`): `platform-rag-document-qa`,
`platform-rag-knowledge-ingest`, `platform-rag-knowledge-search`,
`platform-scheduled-report`, `platform-inbound-triage`, `platform-webhook-llm-store`,
`platform-scheduled-llm-store` (workflows) and `platform-react-starter` (the app
every app build starts from), plus the workflow templates users saved.

```bash
# What fits, and what it leaves to choose (its bindings) and how to adapt it (guide).
curl -s "${auth[@]}" "$BASE/library/templates?kind=workflow&q=report" | jq '.data[] | {_id, name}'
curl -s "${auth[@]}" "$BASE/library/templates/platform-scheduled-report" | jq '.data | {bindings, guide}'

# A NEW draft workflow from it, its named choices filled: { "<node id>.<setting>": value }.
curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' \
  -d '{"name":"Daily sales","bindings":{"summarize.model":"<model _id>","fetch.url":"https://api.example.com/sales"}}' \
  "$BASE/library/templates/platform-scheduled-report/use" | jq '.data.workflowId'
```

A choice not filled stays a placeholder (`__SELECT_CHAT_MODEL__` and the like):
the draft names it as not selected until it is set in the node
(`PATCH /workflows/:workflowId/nodes/:id`). Save a good workflow as your template
with `POST /library/templates { "workflowId", "name", "guide" }`; change it with
`PATCH`, delete it with `DELETE /library/templates/:id`, share it with
`/library/templates/:id/permissions`. SDK: `client.templates.list/retrieve/use/create`.

