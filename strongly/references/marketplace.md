# Marketplace

The Strongly **Marketplace** is a catalog of ready-to-run **offerings** (apps and
agents). A user browses the catalog, reads an offering's deploy config and
license, then **deploys** it into their own account. A deployed offering
becomes a normal Strongly **app** (built, deployed, served behind
the proxy), so once it is running you manage it exactly like any other app. The
platform also ships installable **plugins** (platform extensions such as DataHub)
that you install into your account rather than deploy as an app; see §7.

Read this when the task is: browsing/searching the catalog, inspecting an
offering before install, **deploying an offering and polling it to done**,
listing what the user already deployed, reporting metered **usage** from a
running offering, or installing/managing a **plugin**.

> The catalog calls each listing a "marketplace item"; the usage API calls the
> same thing an "offering" (its `offeringId` is the app's `appName`). They are
> the same object. Item routes are `/marketplace/items/*`; the usage route is
> `/marketplace/usage-events`.

**Auth** follows `SKILL.md`: outside Strongly send `-H "X-API-Key: $STRONGLY_API_KEY"`
to `$HOST/api/v1`; inside Strongly the bearer is auto-injected at
`$STRONGLY_API_URL/api/v1`. Below, `$BASE` is whichever applies, and
`auth=(-H "X-API-Key: $STRONGLY_API_KEY")` outside Strongly. Read scopes are
`marketplace:read`; deploy and plugin install/change/uninstall
need `marketplace:deploy`. Usage events are the exception: only the offering's own
deployed app records them, through its platform connection (§6), never with an
API key.

---

## 1. Browse the catalog

List is paginated and filterable. Filters: `q` (matches name, description,
tags), `vertical` (category), `type` (`app` or `agent`), `featured=true`, plus
`limit`, `cursor`, `sort`.

On a production install the catalog lists only published items, as the
Marketplace page does: a draft is not listed, not counted in `/verticals`, and
`GET /marketplace/items/:id` answers `404` for it.

```bash
# List / search / filter
curl -s "${auth[@]}" "$BASE/marketplace/items?type=app&featured=true&limit=20" | jq '.data'
curl -s "${auth[@]}" "$BASE/marketplace/items?q=resume&vertical=HR"        | jq '.data'

# Categories with counts (to build a vertical filter)
curl -s "${auth[@]}" "$BASE/marketplace/verticals" | jq '.data'

# One offering, full detail
ITEM_ID=f3taqyfqG5oA9xG3p                        # an item id from the list (opaque string)
curl -s "${auth[@]}" "$BASE/marketplace/items/$ITEM_ID" | jq '.data'
```

Before deploying, inspect the offering:

```bash
# The deploy.json the offering ships (the deploy wizard it declares, see section 8)
curl -s "${auth[@]}" "$BASE/marketplace/items/$ITEM_ID/deploy-config" | jq '.data'

# License text
curl -s "${auth[@]}" "$BASE/marketplace/items/$ITEM_ID/license"  | jq -r '.data'
```

| Method | Path | Scope | Purpose |
|---|---|---|---|
| GET | `/marketplace/items` | `marketplace:read` | List/search offerings (`q`: every word is in the name, description, tags, vendor or the apps it works with; `vertical`, `type`, `featured`, `limit`, `cursor`, `sort`) |
| GET | `/marketplace/items/stats` | `marketplace:read` | The offerings counted with the list's filters: `total`, `byType`, `byVertical`, `featured` |
| GET | `/marketplace/verticals` | `marketplace:read` | Categories with item counts |
| GET | `/marketplace/items/:id` | `marketplace:read` | Full detail for one offering |
| GET | `/marketplace/items/:id/deploy-config` | `marketplace:read` | The offering's `deploy.json` |
| GET | `/marketplace/items/:id/license` | `marketplace:read` | License text |

---

## 2. Check what you can wire in (ground the config)

The deploy wizard the offering declares (from `deploy-config` above) may ask the
user to pick an existing addon or an AI model. List the real ones the user has
so you configure the deploy against what actually exists, never a guessed id.

```bash
# Existing provisioned addons (running/deploying) + compatible object-store data
# sources, by type then label, things you can CONNECT to the offering. `type` keeps
# one add-on slot's type, `q` matches the label.
curl -s "${auth[@]}" "$BASE/marketplace/available-addons?type=postgres" | jq '.data'

# AI models available to attach to the offering. `modelType` keeps a purpose's types
# (one or several, comma-separated), `q` matches the name, provider or vendor model id.
curl -s "${auth[@]}" "$BASE/marketplace/available-models?modelType=chat,multimodal" | jq '.data'
```

`available-addons` lists services to connect, not a catalog of addon types to
create. To provision a new addon first, see `references/addons.md`.

| Method | Path | Scope | Purpose |
|---|---|---|---|
| GET | `/marketplace/available-addons` | `marketplace:read` | User's connectable addons + object-store data sources, by type (`type`, `q`) |
| GET | `/marketplace/available-models` | `marketplace:read` | AI models available to attach (`modelType`, several comma-separated; `q`) |

---

## 3. Deploy an offering  ← poll it to done, never assume success

Deploy is **async**: the call returns **202 Accepted** immediately and the build
runs in the background. Body requires `appName` (the offering's own `appName`, such as `blender`) and a
`config` object. `config` must include `marketplaceItemId` and
`termsAccepted: true`; the rest of `config` carries the wizard selections the
offering declared (resources, addons, models, permissions) grounded from §1 and
§2. `config.resources` is the app's `cpu`, `memory`, `disk`, `instances`, and
`useSpot` (spot capacity) with `spotFallback` (default true: on-demand when no
spot is available), and for an `app` offering `gpuType`: one GPU of that type, one of
the offering's `resources.options.gpu` the platform offers (left out or `""`: no GPU;
any other type is refused before anything is created). An `app` offering that
defines its `environment` (the item's `environment` from `GET /marketplace/items/{id}`) runs on
the USER'S OWN environment for its `key`, as if they deployed it themselves: theirs (else one
shared with them) is used; none is created as theirs in their organization (its image builds
there); one at an older catalog `version` that they may change gets a new version (apps on
earlier versions keep their image). The app is pinned to the environment's current version
(`environmentVersion`) and runs at its size: send only `instances`, `useSpot` and
`spotFallback` (`cpu`, `memory`, `disk` or `gpuType` is refused); a disabled environment is
refused. Others use it only when the user shares it (`/environments/{id}/permissions`). An `app` offering that declares
`volumes` takes `config.volumes: [{id, size}]` (`size` one of that volume's
`options.size`; a volume left out gets its `defaults.size`). Every declared volume is
created as a shared volume the deployer owns, mounted in the app, and its data
directory (`/volumes/shared/<volume name>/data`) set in the volume's `envVar`; deleting
the app keeps it. An offering that declares deploy.json `settings`
takes each pick as `config.environmentVariables[<setting envVar>]`: one of that setting's
`options[].value` (left out: its `default`; a value not listed, or a `required` one
missing, is refused). A `streaming_workflow` offering also needs
`config.sessionInitiatorRoles`: the platform roles (`admin`, `developer`, at least one)
allowed to start sessions of the deployed workflow; start from its deploy config's
`permissions.session_initiator_roles`. Any other offering refuses the field. A user who
holds none of the roles is refused a session start with a **403**, even when the
workflow is shared with them. An offering that creates an **agent** (its deploy config's
`installMode: "wizard"`, e.g. Iris, Atlas, Sage, Aria, or a `workflows[]` entry with
`mode: "agent"`, e.g. Policy Management) takes an optional `config.timezone`: the agent's
IANA time zone (`"America/Chicago"`), the same `timezone` `POST /agents` takes. Left out, the
agent runs in UTC, so pass the user's zone when you know it. The agent's prompt clock, local
due times, recurring tasks and heartbeat run in it; change it later with `PATCH /agents/{id}`
`{ "timezone": ... }`. A value that is not a zone is a 400 naming `timezone`
(`errors[0].field`) before anything is created. An offering that **is** an agent (such an
offering whose deploy config has no `healthCheck`: Iris, Expense Review, Policy Management)
also takes an optional `config.agentName`, the agent's name; left out, it is the offering's
own, and a name one of the user's agents or workflows already has is a 409 before anything
is created, so give a name to install the same agent twice. It is created stopped: start it
with `POST /agents/{id}/start` (`result.agentId` of the finished deployment). An agent offering whose
deploy config has a `knowledgeBase` block (Agentic RAG) requires `config.knowledgeBase`:
`{ "existingId": ... }`, a knowledge base the user may use, or `{ "createNew": { "name",
"indexModelId", "embeddingModelId" } }`, a new one created with the install. Ask the user which;
their documents go into `result.knowledgeBaseId` (`POST /library/knowledge-bases/{id}/documents`). Missing `appName`/`config` is a 400, missing `marketplaceItemId` a 400, and
`termsAccepted` not true a 422. A size that cannot run, or a `gpuType`, volume size or settings value the
offering does not offer, is a 400 naming it, answered before the 202: nothing is created (no deployment record, no workload).

```bash
# Kick off the deploy (returns 202, body echoes appName + marketplaceItemId)
curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' \
  -d '{"appName":"'"$ITEM_APP_NAME"'","config":{"marketplaceItemId":"'"$ITEM_ID"'","termsAccepted":true}}' \
  "$BASE/marketplace/deploy" | jq '.data'

# An app offering with a GPU option and a volume (VoiceStudio)
curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' \
  -d '{"appName":"voicestudio","config":{"marketplaceItemId":"'"$ITEM_ID"'","termsAccepted":true,
       "resources":{"cpu":"4","memory":"16GB","disk":"20GB","gpuType":"nvidia-t4"},
       "volumes":[{"id":"data","size":"50GB"}],
       "environmentVariables":{"VOICESTUDIO_DEFAULT_ENGINE":"omnivoice"}}}' \
  "$BASE/marketplace/deploy" | jq '.data'

# An offering that creates an agent (Iris), in the user's time zone (left out: UTC)
curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' \
  -d '{"appName":"iris","config":{"marketplaceItemId":"'"$ITEM_ID"'","termsAccepted":true,
       "timezone":"America/Chicago"}}' \
  "$BASE/marketplace/deploy" | jq '.data'
```

Then **poll the deployment by the `_id` the deploy returned** (`$DEPLOYMENT_ID`):
each deployment has its own record. Use the lightweight status for a percentage, or the
full deployment for created resources. Do not report success until `status` is
`complete` (or the payload's `deployed` is true).

```bash
# Lightweight: status + percentage
curl -s "${auth[@]}" "$BASE/marketplace/deployments/$DEPLOYMENT_ID/status" | jq '.data'

# Full: progress, result (result.appId when done), createdResources, error, governance
curl -s "${auth[@]}" "$BASE/marketplace/deployments/$DEPLOYMENT_ID" | jq '.data'
```

`status` values: `deploying`, `governance-hold`, `cancelling`,
`complete`, `failed`, `cancelled` (`stepMessage` carries the human-readable step).
On `failed`, read the `error` field. Each workload an offering creates is governed
like one the user creates; on `governance-hold` governance blocked one: `governance`
names it and the solutions whose requirements are pending. The deployment keeps what
it created and continues on its own once they are complete (tell the user what is
required; do not redeploy). Cancelling it removes what it created. Progress
`currentStep` maps to `percentage` as:

| currentStep | % | Stage |
|---|---|---|
| 0 | 5 | Configuration |
| 1 | 20 | Addons |
| 1.5 | 30 | Seeding |
| 2 | 40 | ML Models |
| 2.5 | 50 | Workflows |
| 3 | 65 | Downloading app |
| 4 | 80 | Building |
| 5 | 90 | Creating project |
| 6 | 100 | Complete |

List everything the user has deployed, and control an in-progress deploy:

```bash
curl -s "${auth[@]}" "$BASE/marketplace/deployments" | jq '.data'                        # all my deployments
curl -s -X POST "${auth[@]}" "$BASE/marketplace/deployments/$DEPLOYMENT_ID/cancel"     # cancel in-progress; answers the deployment
curl -s -X DELETE "${auth[@]}" "$BASE/marketplace/deployments/$DEPLOYMENT_ID"          # remove a finished deployment's record (204)
```

| Method | Path | Scope | Purpose |
|---|---|---|---|
| POST | `/marketplace/deploy` | `marketplace:deploy` | Start a deploy (`appName`, `config`); returns 202 |
| GET | `/marketplace/deployments` | `marketplace:deploy` | List the user's deployed offerings, newest first (`marketplaceItemId`: one item's) |
| GET | `/marketplace/deployments/:id` | `marketplace:deploy` | Full deploy info (progress, result, createdResources) |
| GET | `/marketplace/deployments/:id/status` | `marketplace:deploy` | Lightweight status + percentage |
| POST | `/marketplace/deployments/:id/cancel` | `marketplace:deploy` | Cancel an in-progress deploy; answers the deployment, `cancelling` |
| DELETE | `/marketplace/deployments/:id` | `marketplace:deploy` | Remove a finished (complete, failed, cancelled) deployment's record; 204 |

`:id` on the deployment routes is the deployment's **`_id`**: `POST /marketplace/deploy` answers the deployment it started (202), as `GET /marketplace/deployments/:id` shows it. It is not the marketplace item id or an app id.

---

## 4. After deploy: it is a regular app

When `status` is `complete`, the full deployment payload's `result.appId` is the
new app. From there it behaves like any Strongly app: it is served behind the
proxy (its base path is `STRONGLY_URL`, which the platform sets), reads the signed-in user from
a JWT, and gets wired connections via `STRONGLY_SERVICES`. Manage it (status,
logs, env, start/stop, versions) with the `/apps` routes, and follow the
proxy/asset, identity and manifest guidance in **`references/apps.md`** (the
build reads `strongly.manifest.yaml`; `deploy.json` is the deploy wizard you saw
in `deploy-config`).

---

## 5. Blender: install, start, connect, add-ons

For "run Blender on Strongly", "Blender with Claude" or "my laptop is too slow for Blender".
**Blender** (`appName: "blender"`) runs in the browser on a machine the user
starts and stops. Once connected, you work in the scene they have open. Go in this order and
skip what is already done.

1. **Is it there?** `list_apps` with `q: "blender"`. Running: go to 4. Stopped: go to 3.
2. **Install.**
   - `list_marketplace_items` with `q: "blender"`, then `get_marketplace_item_deploy_config`
     for the sizes and GPU types on offer. No item: this install does not offer it; say so.
   - Ask the user for the size, with its cost, before you deploy: 4 CPU / 8 GB with no GPU for
     modeling and small scenes; an NVIDIA T4 or L4 with 16 GB for Rendered view and short clips;
     an A10G or L40S with 32 GB for large scenes. The GPU is fixed when the app is created.
     Never pick a GPU for them.
   - The user accepts the terms, not you: set `termsAccepted: true` only after they say so.
   - `deploy_marketplace_app`:

     ```json
     {"appName": "blender",
      "config": {"marketplaceItemId": "<item id>", "termsAccepted": true,
                 "resources": {"cpu": "4", "memory": "16GB", "disk": "20GB", "gpuType": "nvidia-l4"},
                 "volumes": [{"id": "data", "size": "50GB"}]}}
     ```

   - Poll `get_marketplace_deployment_status` until it is `complete`, then `get_app_status`
     until the app runs. A GPU app can wait for a free machine of that type: report the reason
     `get_app_status` gives, never call it ready.
3. **Start** a stopped one with `start_app` (or `strongly apps start <app name>`; an app installed from the Marketplace is named
   `blender-<id>`) and poll
   `get_app_status`.
4. **Give the user its address** and ask them to open it. Blender fills the page.
5. **Connect**, from the user's AI tool over MCP. Nothing is clicked in Blender.
   - Claude Code: give the user this command to run in their terminal, with the app's address filled
     in. They put in their own Strongly API key; never ask them to paste it to you:
     `claude mcp add --transport http blender https://<app address>/mcp --header "X-API-Key: <key>"`
     Then they start Claude Code again with `claude --continue`, which keeps this conversation.
   - Claude or ChatGPT: the owner opens `https://<app address>/connect`, clicks **Turn on**, adds
     the address shown as a custom connector, then clicks **Allow**.
6. **Check** that you now have the `blender` tools (Claude Code lists them under `/mcp`) and
   make one small call before you promise anything.
7. **Work in it.** Every file stays in the folder the connector names, written as a full path
   without `../`. Every render, a still too, goes in the background
   (`start_background_render`); `show_picture` shows you a finished frame.
   How to build something that looks right:
   - **Ask for one picture of the finished look**, or make one with the user, and build to it.
   - **Write the sizes down first**: every part with its size, place and what it touches. The user
     agrees to the list before you model.
   - **One part at a time**, real units, edges beveled. Then check the whole: nothing floats,
     nothing cuts through.
   - **Look at a render after every change** beside the picture, and compare numbers (proportions,
     gaps, brightness), not impressions. At most three rounds, then show the user. If you can start
     a fresh agent, have it judge instead of you: at most five faults, each with a fix in numbers.
   - **Model in code what a ruler can measure** (rooms, furniture, vehicles). People and animals
     come out as toys: use a generator or a library, then clean, rig and light them in Blender.
   - **Save a copy** under a new name before a large change. After a call that got no answer, look
     at the scene before you repeat it: it usually finished.
8. **Add-ons.** The user installs them in Blender, as on any computer: **Edit > Preferences > Get
   Extensions** for Blender's catalog; **Repositories > + > Add Remote Repository** for a seller's
   own (its address, and the access token the seller gave them); a `.zip` uploaded with the panel
   at the left edge goes in with **Install from Disk**. They stay when the app stops and background
   renders have them. Linux x64 versions only. Never ask for a token: the user pastes it in Blender.
9. **When the user is done**, offer to stop the app (`stop_app`): it costs money while it runs.
   Their files stay on its volume and the next start opens the scene they left.

The user guide has the same steps: **Marketplace > Blender**.

---

## 6. Report metered usage from a running offering

A deployed offering that is billed per use emits **one usage event** at the
moment of use. The event is idempotent per `idempotencyKey`, so a retry never
double-counts.

Only the **offering's own deployed app** records its usage. The app calls the
platform from inside the app at `$STRONGLY_API_URL/api/v1` with **no API key**:
the platform signs the call with the app's own identity. An
API key (even one with `offering-usage:write`), a browser session, or any other
workload is refused with **403**, whoever holds it.

```bash
# From inside the offering's running app pod (no X-API-Key, no Authorization)
curl -s -X POST -H 'Content-Type: application/json' \
  -d '{"offeringId":"my-resume-app","meterKey":"resumes","quantity":1,
       "idempotencyKey":"resume-8f21c-2026-09-15"}' \
  "$STRONGLY_API_URL/api/v1/marketplace/usage-events" | jq '.data'
```

Required: `offeringId` (the app's `appName`), `meterKey`, `quantity` (a positive
finite number), `idempotencyKey` (non-empty string). Optional `occurredAt`
(ISO-8601; defaults to ingest time).

Responses and rules:
- **201** `{ eventId, deduplicated: false }` on a new event; **200**
  `{ deduplicated: true }` when the same `idempotencyKey` was already recorded.
- The calling app must be a live deployment of `offeringId`; any other caller
  is a **403** (`forbidden`).
- The org is the calling app's organization, **never** the body: an app can
  only meter its own org.
- `meterKey` must be a metered item on the org's live offering subscription. No
  live subscription is a **422** (`no-subscription`); an unknown meter is a
  **422** (`unknown-meter`, and the error lists the billed meter keys).
- Non-positive/non-finite `quantity` or an empty `idempotencyKey` is a **422**;
  a bad `occurredAt` is a **422**.

| Method | Path | Scope | Purpose |
|---|---|---|---|
| POST | `/marketplace/usage-events` | the offering's own app (workload identity, no API key) | Record one metered usage event (idempotent) |

---

## 7. Plugins: installable platform extensions

A **plugin** is a platform extension you install into your account (not deployed
as an app). Each plugin declares a config schema and feature toggles; once
installed and enabled it augments the platform. The current example is
**DataHub**, which pushes workflow lineage and ML model / AutoML / drift metadata
to a DataHub catalog. Plugins live under `/plugins/*`.

Managing plugins is restricted to the people your installation allows (an
admin, and on some installations also a developer, for their own organization).
A call without that access returns **403**.

```bash
# Browse the plugin catalog (a plain array; each entry: id, displayName,
# description, configSchema[], features[]).
curl -s "${auth[@]}" "$BASE/plugins" | jq '.data'

# What is already installed (paged; secrets are never returned).
curl -s "${auth[@]}" "$BASE/plugins/instances" | jq '.data[] | {_id, pluginId, enabled, status}'
```

Install with the plugin's `pluginId`. `values` is a flat map keyed by the
plugin's `configSchema` fields; `features` is a map of feature id to boolean
(defaults apply when omitted). Installing an installed plugin again updates its
config and turns it on. Required config fields are enforced. The answer is the
instance; its `_id` addresses it from then on.

```bash
# Install / configure DataHub (values.datahubBaseUrl + values.authMode).
INSTANCE=$(curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' \
  -d '{"pluginId":"datahub","values":{"datahubBaseUrl":"http://datahub-gms:8080","authMode":"pat","datahubToken":"<pat>"},
       "features":{"lineage":true,"modelSync":true}}' \
  "$BASE/plugins/instances" | jq -r '.data._id')

# Turn it off without uninstalling, on again, then uninstall (204).
curl -s -X PATCH "${auth[@]}" -H 'Content-Type: application/json' -d '{"enabled":false}' "$BASE/plugins/instances/$INSTANCE" | jq '.data.enabled'
curl -s -X PATCH "${auth[@]}" -H 'Content-Type: application/json' -d '{"enabled":true}'  "$BASE/plugins/instances/$INSTANCE" | jq '.data.enabled'
curl -s -X DELETE "${auth[@]}" "$BASE/plugins/instances/$INSTANCE" -o /dev/null -w '%{http_code}\n'
```

Errors: a missing required config field is a **400** (`validation-error`); an
unknown plugin id or instance is a **404** (`not-found`); no access is a **403**.
Turning stripe-app-payments off or uninstalling it while any app still charges
is a **409** (`invalid-state`): turn off paid access on each app first.

| Method | Path | Scope | Purpose |
|---|---|---|---|
| GET | `/plugins` | `marketplace:read` | The installable plugins (schema + features), a plain array |
| GET | `/plugins/instances` | `marketplace:read` | The installed instances the caller can see (paged) |
| POST | `/plugins/instances` | `marketplace:deploy` | Install or reconfigure (`pluginId`, `values`, `features`); `201` with the instance |
| GET | `/plugins/instances/:id` | `marketplace:read` | One instance |
| PATCH | `/plugins/instances/:id` | `marketplace:deploy` | `enabled`, `values`, `features`; answers with the instance |
| DELETE | `/plugins/instances/:id` | `marketplace:deploy` | Uninstall (`204`) |

---

## 8. An offering's deploy wizard (`deploy.json`)

A marketplace offering ships a `deploy.json` beside its code: the deploy **wizard**
the marketplace shows (its steps, who can reach the app, resource choices, the
addons and AI models it provisions). It is NOT the build manifest: the app itself
builds from `strongly.manifest.yaml` like any app (`references/apps.md` section 6).
`addons[].id` becomes the `configId` the running app matches in
`STRONGLY_SERVICES`. Grounded in the working **kanban** offering:

```json
{
  "name": "kanban",
  "displayName": "Kanban",
  "version": "1.0.1",
  "type": "app",
  "description": "Project management board with real-time collaboration",

  "steps": [
    { "id": "permissions", "title": "Access Control", "required": true },
    { "id": "resources",   "title": "App Resources",  "required": true },
    { "id": "addons",      "title": "Database",       "required": true }
  ],

  "permissions": {
    "allowPublic": true, "allowUserSelection": true, "defaultPublic": false
  },

  "resources": {
    "defaults": { "cpu": "0.5", "memory": "1GB", "disk": "5GB", "instances": 1 },
    "options":  { "cpu": ["0.5","1","2"], "memory": ["1GB","2GB","4GB"],
                  "disk": ["5GB","10GB","20GB"], "instances": [1,2,3] }
  },

  "addons": [
    {
      "id": "mongodb", "type": "mongodb", "required": true,
      "label": "Board Database", "allowExisting": true,
      "defaults": { "cpu": "0.5", "memory": "1GB", "disk": "10GB", "replicas": 1 },
      "options":  { "cpu": ["0.5","1","2"], "memory": ["1GB","2GB","4GB"], "disk": ["10GB","25GB","50GB"] },
      "backupConfig": { "configurable": true, "defaultEnabled": true,
                        "defaultSchedule": "daily", "defaultRetention": 7,
                        "scheduleOptions": ["hourly","daily","weekly"] }
    }
  ],

  "aiGateway": { "required": false },

  "environmentVariables": {
    "configurable": false,
    "defaults": { "NODE_ENV": "production" }
  },

  "healthCheck": { "path": "/health", "port": 8080, "initialDelay": 30,
                   "period": 30, "timeout": 10, "failureThreshold": 3 }
}
```

Field reference:

| Key | Purpose |
|---|---|
| `name` / `displayName` / `version` / `type` / `description` | Identity of the offering in the marketplace (`type` `"app"` here is the offering kind, not the build type; the build type is `strongly.manifest.yaml`'s). |
| `steps[]` | The deploy-wizard steps shown to the user (`id` ∈ `permissions`, `resources`, `addons`, `ml-models`, `ai-models`, `volumes`), each `required` or not. |
| `permissions` | `allowPublic`, `allowUserSelection`, `defaultPublic`, who can reach the app. A `streaming_workflow` offering also names `session_initiator_roles` (platform roles `admin`, `developer`): the roles the wizard starts from for who may start its sessions; no other type carries it. |
| `resources` | `defaults` + selectable `options` for `cpu`, `memory`, `disk`, `instances`, and for an `app` offering `gpu`: `defaults.gpu` `"none"` (CPU) and `options.gpu` the GPU types the app can run on (`nvidia-t4`, `nvidia-l4`, `nvidia-a10g`, ...); the wizard offers those the platform runs, the deploy sends the choice as `config.resources.gpuType`. |
| `environment` | `app` offerings, optional: the environment the offering defines, `{ key, name, description, version, baseImage or dockerfile, vcpu, memoryGb, storageGb, gpuCount, gpuType }` (`key` stable and lower-case-hyphenated; `version` `"1.0.0"`; exactly one of a pinned `baseImage` (explicit tag or digest) or a `dockerfile` with its `FROM`; `gpuType` only with `gpuCount` above 0). Its `marketplace.json` entry carries the same block (the platform deploys from the listing; `validate-marketplace.py` checks they match). A deploy runs the app on the deployer's own environment for `key` (created or given a new version as above) and sizes it by it, so `resources` then gives only `instances` (a `cpu`, `memory`, `disk` or `gpu` beside it makes the deploy config invalid). The offering page (Requirements) and the wizard's resources step show it. An offering that ships its own Dockerfile builds `FROM` its image itself. |
| `volumes[]` | `app` offerings: persistent volumes the app keeps its data on. Each `{ id, label, description, envVar, defaults: { size }, options: { size: [...] } }`. Every one is created on deploy (`<app name>-<app id>-<id>`, a shared volume the deployer owns), mounted in the app, and `envVar` set to its data directory `/volumes/shared/<volume name>/data`. Deleting the app keeps it. The app's disk grows by the volume sizes (an app sized by an `environment` keeps them on that environment's disk). |
| `addons[]` | Managed stores to provision: `id` (this becomes the `configId` you match in `STRONGLY_SERVICES`), `type`, `required`, `allowExisting`, `internal` (hide from users), `defaults`/`options`, `backupConfig`. |
| `aiGateway` | `{ required, minModels, maxModels, supportedProviders }`, AI models the app can use. |
| `ai_models[]` | What the app uses AI models for, one wizard card per purpose: `{ purpose, modelTypes, description, optional?, multiple?, voice? }`. `modelTypes` are the model types that can serve it; `multiple: true` lets the user pick several models (e.g. VoiceStudio `tts`, `stt`), otherwise one. Deploy takes `config.aiModelsByPurpose` (`{ llm: "<id>", tts: ["<id>", "<id>"] }`, every id also in `config.aiModels`). Each model reaches the app with the purposes it was picked for: `aigateway.available_models[].purposes` (`[]` for a model picked without one). The app picks its models by `purposes`, never by guessing from `modelType`. |
| `models[]` | ML models to deploy alongside the app (`artifact`, `framework`, `inference.endpoint`). |
| `environmentVariables` | `{ configurable, defaults }`, non-secret config injected as env vars. |
| `healthCheck` | `{ path, port, initialDelay, period, timeout, failureThreshold }`, the readiness path (serve it, see §1). |
| `seedData` | Optional one-time init script run on deploy. |
| `settings[]` | Choices the deploy wizard asks for (step `settings`), each written to the app's environment. Each `{ id, type: "select", label, description, envVar, default, required?, options: [{ value, label, description }] }`. The pick is sent as `config.environmentVariables[envVar]` (the wizard starts from `default`); a value not in `options`, or a `required` one missing, is refused before anything is created; one left out gets `default`. |

An `app` offering that runs on a GPU and keeps its data on a volume declares the
blocks like this (VoiceStudio):

```json
"resources": {
  "defaults": { "cpu": "4", "memory": "16GB", "disk": "20GB", "instances": 1, "gpu": "none" },
  "options":  { "cpu": ["2", "4", "8"], "memory": ["8GB", "16GB", "32GB"], "disk": ["20GB", "50GB"],
                "instances": [1], "gpu": ["nvidia-t4", "nvidia-l4", "nvidia-a10g"] }
},
"volumes": [
  { "id": "data", "label": "VoiceStudio data", "description": "Voices, recordings and transcripts",
    "envVar": "VOICESTUDIO_DATA_DIR",
    "defaults": { "size": "50GB" }, "options": { "size": ["20GB", "50GB", "100GB"] } }
],
"settings": [
  { "id": "engine", "type": "select", "label": "Default voice engine",
    "description": "The engine new projects use", "envVar": "VOICESTUDIO_DEFAULT_ENGINE",
    "default": "omnivoice", "required": true,
    "options": [ { "value": "omnivoice", "label": "OmniVoice", "description": "Built-in" },
                 { "value": "gateway", "label": "AI Gateway", "description": "A gateway TTS model" } ] }
],
"steps": [
  { "id": "resources" },
  { "id": "settings" },
  { "id": "volumes" }
]
```

`gpu` `"none"` is CPU. The app reads its volume's data directory from the `envVar`
(`VOICESTUDIO_DATA_DIR=/volumes/shared/<volume name>/data`).

---

## Checklist
- [ ] Browse/filter with `GET /marketplace/items` (`q`, `vertical`, `type`, `featured`); read one with `/items/:id`.
- [ ] Inspect `/deploy-config` and `/license` before installing; a streaming workflow offering also needs `config.sessionInitiatorRoles`.
- [ ] Ground the deploy `config` against real `available-addons` / `available-models`, never a guessed id.
- [ ] An offering's deploy.json `ai_models[]` picks go in `config.aiModelsByPurpose` (one id; a list for a `multiple` purpose); the app reads them as `available_models[].purposes`.
- [ ] An offering's deploy.json `settings[]` picks go in `config.environmentVariables[envVar]`, one of each setting's `options[].value` (left out: its `default`).
- [ ] An `app` offering's `config.resources.gpuType` and `config.volumes` come from its deploy.json `resources.options.gpu` and `volumes[]`; its volumes stay when the app is deleted.
- [ ] Deploy needs `appName` + `config` with `marketplaceItemId` and `termsAccepted: true`; it returns 202.
- [ ] Poll `/marketplace/deployments/:id/status` (by the deployment's `_id`) until `status` is `complete`; never claim success before that; read `error` on `failed`.
- [ ] Once complete, treat `result.appId` as a normal app and use `references/apps.md` (`/apps` routes, proxy, identity, manifest).
- [ ] Usage events: one per use, unique `idempotencyKey`, positive `quantity`; a 200 `deduplicated:true` is success, not an error.
- [ ] Plugins: browse `GET /plugins`, install with `POST /plugins/instances` (`pluginId`, `values` matching the plugin's `configSchema`; `marketplace:deploy`); `PATCH /plugins/instances/:id` `{enabled}` turns one on or off and `DELETE` uninstalls it; managing them needs an admin (or, on some installations, a developer).
