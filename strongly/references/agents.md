# Agents

A Strongly **agent** is a **workflow run in agent mode as a long-running
service**. You build (or promote) a workflow, flip it to `mode: 'agent'`, start
it, and then chat with it over threads. Because an agent *is* a workflow, everything
in `references/workflows.md` applies to its node graph, and its language model is
an AI Gateway model (`references/ai-gateway.md`).

Read this when the task is: creating or promoting an agent, configuring its
brain (personality, model, policies), **starting it and confirming it is
actually running before you chat it**, holding a conversation, changing its
model, or tearing it down.

> **The one contract that bites everyone: an agent must be confirmed RUNNING
> before you chat it.** A freshly created agent is a DRAFT that is not running. Chatting
> a non-running agent is a DEPLOY failure, not the agent's answer. Always
> `start` then poll `GET /agents/:id/status` until it reports `healthy`, and read
> the logs on any empty or null response. Details in section 4.

**Auth** follows `SKILL.md`. Outside Strongly, set the host and key once; inside
Strongly the bearer is auto-injected and `$BASE` is `$STRONGLY_API_URL/api/v1`.

```bash
BASE="$HOST/api/v1"; auth=(-H "X-API-Key: $STRONGLY_API_KEY")   # outside Strongly
# Inside Strongly (a workspace, app or job): BASE="$STRONGLY_API_URL/api/v1"; auth=()   # signed in as you, no key
```

An agent is only for the user who made it: it is never made public, and nobody
else chats with it or changes it. The one way to share an agent is to let
someone clone it: share it with the `cloner` role ("Agent clones", section 2)
and they make their own clone of it, which they own. To give others what an
agent knows without a clone, share its knowledge bases (section 8) and its
memories, rules and preferences (`references/library.md`); prompts and skills
have no per-item sharing.

All agent routes carry the `agents:read` or `agents:write` scope. Responses use
the standard envelope (see `SKILL.md`): `data` on success, lists page with `cursor` / `meta.nextCursor`, and a failure is problem details whose `detail` and `code` to surface.

---

## 1. The lifecycle (the golden path)

Every reliable agent flow is the same shape. Do not skip the poll.

1. **Create** an agent: `POST /agents` (the Agent Builder create), or
   `POST /workflows/:id/promote` an existing workflow.
2. **Configure** the brain if needed: `GET/PATCH /agents/:id/config`
   (name, description and graph: `PATCH /agents/:id`).
3. **Start** it: `POST /agents/:id/start`.
4. **Poll** `GET /agents/:id/status` until it reports `healthy`. Check the start
   result's `mcpRegisterFailures` first.
5. **Create a thread** (`POST /agents/:id/threads`), then **chat**
   (`POST /agents/:agentId/threads/:id/runs`, SSE).
6. Change model / stop / delete as needed.

A create leaves the agent in DRAFT (not running). Bringing it LIVE is `start`,
**not** `redeploy` (redeploy only restarts an already-running agent, see section 6).

An agent always runs as its OWNER, whoever starts it: its identity, its
services and its usage are the owner's (a clone's, its user's), on every start,
stop, redeploy, wake and base sync. Only its owner and the owner of the app it
belongs to may start, stop, wake or redeploy it (403 otherwise);
each is in the audit log with the caller and the owner.

---

## 2. Create or promote an agent

### 2a. From the Agent Builder wizard (recommended)

`POST /agents` is the one-shot create the Agent Builder UI
uses. It auto-provisions required add-ons, builds the brain workflow, and seeds a
Library scoped to the agent. `name` is required. `timezone` is optional: the
agent's IANA time zone (e.g. `"America/Chicago"`; a value that is not a zone is
`400 validation-error`); left out, the agent runs in UTC, so pass the user's
zone when you know it. Timestamps stay
stored in UTC, but the agent runs in its zone: the current time in its prompt is
shown in it, local due times it is given (`dueLocal`) are converted with it,
recurring tasks fire at local times in it (daylight-saving correct) and its
heartbeat cron runs in it. `GET /agents/:id`, `GET /agents` and the clones list
show it. Change it with `PATCH /agents/:id { timezone }` (an agent always has a
zone: `timezone: null` is `400 validation-error`, never a removal): the agent's open
recurring tasks are re-timed to the new zone at once (daily 08:00 stays 08:00
local); one-off tasks keep their moment in time. **Pass a real `aiModelId`**
(resolve one from `references/ai-gateway.md`, `GET $BASE/ai-gateway/models`) when building
programmatically: omit it and the brain keeps the literal `{{AI_MODEL_ID}}`
placeholder and `start` rejects it with `422 unresolved-model-placeholder`.

```bash
AGENT_ID=$(curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' \
  -d '{"name":"Support Bot","description":"Answers order and shipping questions.",
       "personality":"Warm, concise.","aiModelId":"<ai-model-_id>",
       "timezone":"America/Chicago"}' \
  "$BASE/agents" | jq -r '.data._id')
```

Notable optional fields on the wizard body: `description` (what the agent is
for, shown in the agent list and on its Overview; ask the user for one),
`personality`, `operatingPromptId`
or `operatingPromptName`, `stanAware` (recommend STAN for things the agent can't do;
default `false`: the agent says plainly what it can't do and never mentions STAN, right
for any agent whose users are not the platform's builders), `referenceKey` (e.g. `"atlas"`), `responseFormat`
(`json_object` | `text`; a `json_object` agent always answers JSON and never asks a clarifying question), `fallbackModelIds[]`, `contextPolicy`, `sessionPolicy`,
`heartbeat` (`{ enabled, cron }` for autonomous wakeups; the cron runs in the
agent's `timezone`, and `heartbeat.timezone` no longer exists),
`connectors[]`, `training` (`{ memory[], rules[], skills[], tasks[] }`),
`sharedLinkedIds[]`, `knowledgeBaseIds[]` (the knowledge bases it has from its first start,
each one you may use, else `404 not-found` and no agent is created), `encryptConversations`
(each person's conversations, memory, tasks and files encrypted with their own key; fixed at
creation, default `false`), `builtInTools` (`{ disabled: [...], readOnlyFamilies: [...] }` over families
`memory|rules|skills|tasks|prompts|artifacts|preferences|computer|code_execution`,
default is ALL disabled; `readOnlyFamilies` lists enabled families the agent may only
read: `skills`, so it reads and follows skills and never creates, changes, deletes or
restores one; an agent is given tasks, `training.tasks` included, only with `tasks` enabled,
else `409 invalid-state`), and `workspace` (a persistent code-execution workspace,
provisioned at start).

To let an agent call one of its owner's Strongly apps, add the `api-caller`
connector with the Strongly app target: `{ "tileId": "api-caller", "label":
"Call any REST API", "category": "apis", "config": { "target": "app", "appId":
"<app id>", "appPath": "/api/items" } }` (`appPath` optional: the path used when
the agent names none). Its API Caller tool calls the app through the platform's
app proxy, signed as the agent's owner (the app gets their `X-Strongly-User-Token`);
no key or token. With `target: "url"` (the default) it calls external URLs
(credentials are its own fields: `authType` `none` | `bearer` (`Authorization: Bearer`) |
`header` (the key in `authHeader`, default `X-API-Key`), `token` (a password field, stored
encrypted), and an optional `baseUrl` a relative URL is called under) and refuses an app's address on the platform
(`<platform>/api/proxy/...`; its own `<slug>.<apps domain>/...` answers 401): use the app target.

Reference-agent starting points (for prefilling the wizard) are served by
`GET /agents/templates` (and one: `GET /agents/templates/:key`, key
`iris|atlas|sage|aria`). Check a proposed name with
`GET /agents/name-availability?name=...` (names are unique per user).

The connectors an agent can be given, and the fields each asks for, come from
`GET /agents/connectors` (a plain array of categories, each with its
`connectors[]`; `q` finds one by name). Every app, database and storage node a
workflow can use is in it, and an agent runs the same node: the agent picks the
operation and writes the query, and never picks the account or the database. A
database or storage connector asks for `dataSourceId`, or for `connectionType`
(`addon` or `datasource`) with `addonId` or `dataSourceId`: send the id of the
data source or running add-on the user named. A connector backed by a workflow node asks for that node's
connection fields (`fields[]`: `key`, `label`, `type`, `required`, `default`,
`options`, `showIf`, `secret`), so the API Caller asks for `target`, `appId` and
`appPath`, and SMTP for its host, port, user and password. Send one as
`connectors: [{ tileId, nodeType, addOnType, label, category, config }]` with
`config` keyed by its fields. A connector listed with `unavailable` cannot be
given now (its node is not in the node catalog): say why and do not send it; sent
anyway, it is refused. A field of type `custom` with `customType: oauth-connect`
(a node's Connect field: the user approves access in the vendor's own window, for
Google, Microsoft, HubSpot, Salesforce, Jira and the other OAuth vendors, through
the install's connection app) can only be completed in the web builder or the
workflow node's configuration; a vendor whose app the administrator has not set
up says so there. Fields of type `password` (an API key or token of a key-based
vendor) are sent in `config` and stored encrypted.

**MCP servers.** Connector `mcp-server` gives the agent the tools of any MCP
server on the internet: `config: { url, signIn: "none" | "token" | "oauth" }`
(`oauth` is completed by the user in the web builder; for `token` the user
enters the token there). The server's tools are read when the agent is saved;
`POST /workflows/{agentId}/nodes/{nodeId}/refresh` reads them again. One more
server is one more connector: `tileId` `mcp-server-2`, `mcp-server-3`, ... In a
workflow it is the node `mcp-server` (category `sources`): `operation`
`listTools`, or `callTool` with `tool` and `arguments` (a JSON object).

**Inbound channels: starting an agent from outside.** Two connectors start the
agent instead of giving it a tool: `webhook` (HTTP Webhook; `config.provider`
is `generic`, `slack`, `github`, `stripe` or another signing provider, and
`config.secret` the secret the provider signs with; a generic caller with no
secret gets one made) and `email-inbound` (Inbound Email; the IMAP mailbox
login and `pollInterval`). Neither is a node of the agent. While the agent runs,
each deploys a workflow of its own, owned by the agent's owner: the webhook (or
the mailbox check), then the agent-trigger node, which starts one agent run per
delivery on a new conversation on the agent's page, with what was sent as the
message (a webhook's JSON body, a Slack event, a check's new emails). Start
deploys them (`inboundFailures` in its answer names a channel that did not
deploy, and why); stop stops them, each workflow kept with its run history;
delete, or removing the connector and redeploying, deletes them; after a
connector change, redeploy. The webhook's address is `https://<platform>/api/v1/webhooks/<workflow id>`
and stays the same across restarts: the user copies it, and the generated secret,
from the agent's Settings -> Channels. A generic caller signs each request
(`X-Webhook-Signature`: hex HMAC-SHA256 of the raw body, keyed by the secret) or
sends a Strongly API key with the `workflows:execute` scope in `X-API-Key`.
Slack: the Slack app's Event Subscriptions Request URL is that address (set it
while the channel is live: Slack checks it at once), with the bot events
`app_mention` and `message.im` (bot scopes `app_mentions:read`, `im:history`).
A message a bot posted, the agent's own replies included, never starts a run,
and a delivery Slack retries starts no second run.

### 2b. Promote an existing workflow

If the user already has a workflow, promote it:

```bash
curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' \
  -d '{"toolWorkflowIds":["<wf-a>","<wf-b>"],"description":"Triages inbound tickets."}' \
  "$BASE/workflows/$WORKFLOW_ID/promote"
```

`description` becomes the agent's (the workflow keeps its own when it is left out).
A marketplace agent install takes the offering's description; a clone keeps its
base's (read-only on the clone).

Promote validates that the workflow has a function-calling node, a resolved LLM
model, and at least one trigger. On a validation failure it returns
`422 validation-failed` with the per-rule errors in the problem's `errors`. The reverse
is `POST /agents/:id/demote` (flip back to a plain workflow; it does NOT stop
a running agent, so `stop` first).

---


**What an agent may do (every agent).** Each agent carries `allowedFeatures`:
anything that creates or controls platform resources is a feature (`projects`,
`workspaces`, `apps`, `addons`, `datasources`, `deployments`, `workflows`,
`models`, `jobs`, `sharing`, `stan`), and the agent may use only those it is
granted (`GET/PATCH /agents/:id/allowed-features {allowedFeatures}`; UI: agent
Overview, "What this agent may do"). A new agent is UNRESTRICTED (every feature:
it may do whatever its owner may) until its owner restricts it with a shorter
list. A restricted agent is offered only the tools of its features, and anything
else it tries (from its runtime or code in its workspace, at the API and every
platform service) is refused: 403 `feature-restricted` naming the feature. A
clone has exactly its base's features. A clone is never duplicated, exported
or saved as a template (403 `clone-not-copyable`): clone the base again.

**Agent clones.** An agent is only for its user; to give others the agent you
built, they CLONE it (the agent is the BASE). Share a base to clone:
`POST /agents/:id/permissions/members {userId, role: "cloner"}` (platform users
and app users; it grants no use or change of the base; UI: agent Permissions
tab); they list it with `GET /agents/clonable` and clone with
`POST /agents/:id/clone` with body `{ timezone }` (optional, IANA: the clone's
user's time zone; left out, the clone takes its base agent's zone, UTC when
the base has none). An app can clone its base for each user (apps
reference, "An agent for each user").
- Unsharing a base from a user who has a clone of it:
  `DELETE /agents/:agentId/permissions/members/:userId?clones=keep|suspend|delete`
  (required when they have one: 400 naming the clone without it; ASK the owner which).
  keep = the clone keeps working as it is, read-only, no longer synced; suspend =
  stopped, start refused (409 `clone-suspended`) until shared again, records kept;
  delete = deleted with its user's records. A kept/suspended clone shows
  `unsharedAs`/`unsharedAt` (clones list, agent, config); sharing again restores sync.
  An app's clone is not affected. SDK `agents.remove_member(id, user, clones=...)`.
- OFFICIAL layer: everything the base provides (name and description,
  instructions, model, skills, rules, prompts, knowledge, tools, connectors,
  data sources, add-ons, settings, pins) flows to every clone and is read-only
  there: renaming the base renames every clone on sync (a user who has another
  agent of that name gets "<name> (2)"); any change on a clone is
  403 `clone-follows-base`; change the base. The one exception is the clone's
  `timezone`: its user (or their app) changes it with
  `PATCH /agents/:id { timezone }`. Base changes sync to every clone
  and redeploy running ones (`GET /agents/:id/clones`: inSync, baseSyncError;
  `POST /agents/:id/sync` retries).
- PER-USER layer: the clone's user adds their own memories, tasks, knowledge
  bases (`POST /library/knowledge-bases {cloneId}`), preferences, artifacts,
  sessions, and skills/rules/prompts linked to the clone, beside the official
  ones.
- A clone acts as its user, and uses the base's data sources as its user. It
  runs as its user even when the app's owner or an admin starts or redeploys it.
  A platform user's clone uses their own access to everything else the base
  uses: cloning is refused (403, naming each) when they may not use a model,
  data source, tool workflow or MCP server the base uses; share those first. It
  has exactly the base's features and cannot loosen them.
- Add-ons, "For each clone": the base's OWNER (only; never on a clone, never the
  person cloning) chooses per add-on what each clone gets:
  `GET /agents/:id/addons` (each: cloneAddonMode, availableCloneAddonModes,
  separateSpaceRefusal, clones), `PATCH /agents/:agentId/addons/:id
  {cloneAddonMode: "separate-space" | "new-addon" | null}`. "separate-space" =
  A separate space in this add-on (one add-on; each clone gets its own
  isolated database and login, made with the clone, removed with its data on
  delete; a clone cannot read another clone's space; lower cost);
  "new-addon" = A new add-on of the same type and size per clone. Neo4j,
  Greenplum, SurrealDB, Kafka, MQTT and Milvus before 2.5 offer only
  "new-addon". ASK the owner which. Unchosen: cloning is 400
  `clone-addon-mode-required` (names the add-on); fixed while a clone holds one
  (409 `clone-addon-mode-in-use`). A clone never gets the add-on's own login:
  the add-on's connection details it receives carry its space's login and database,
  `connection.key_prefix` (Redis: keep every key under it) or
  `connection.vhost` (RabbitMQ). On a clone `GET /agents/:id/addons` shows what
  it holds (space name/database/keyPrefix/vhost, or newAddonId). SDK
  `agents.addons(id)`, `agents.set_clone_addon_mode(id, addon_id, mode)`.
- An app user's clone never adds data sources or add-ons itself, whatever the
  base grants. A clone's `GET /agents/:id/config` names its base (`baseAgentName`)
  and its sync state (`baseSyncedAt`, `baseSyncError`); on a clone,
  `GET /agents/:id/library-references` marks each item `fromBase` (official,
  read-only) or not (the user's own).
- A base can't be deleted while it has clones (or while an app clones it):
  422 `resource-in-use`. A second clone of the same base is 409 `conflict`.
- To put a user on another base, MOVE their clone, never delete and re-clone
  (deleting deletes their per-user layer): `POST /agents/:id/move {baseAgentId}`
  by the clone's user (an app with the user's X-Strongly-User-Token), onto a
  base they may clone. The clone keeps its id and every record keyed to it
  (memories, rules, skills, prompts, tasks/reminders, threads, preferences,
  artifacts, knowledge bases, add-on spaces) and takes the new base's official
  layer by a sync (running clones redeployed). Answers the clone with `moved`
  (false when already on that base) and `sync {synced, failed}`. 400
  `validation-error` when one base seals conversations and memory per person
  (`encryptConversations`) and the other does not; 409 `conflict` when the user
  already has a clone of the new base. STAN tool `move_agent_clone`; SDK
  `agents.move(agent_id, base_agent_id)`.

**Library versions (every agent).** An agent reads the latest version of each
Library item it uses unless pinned: `GET /agents/:id/library-references` lists
each item (`type`, `id`, `name`, `latestVersion`, `pinnedVersion`), and
`PATCH /agents/:agentId/library-references/:id {pinnedVersion: n | null}` pins or
unpins (409 `pinned-version-missing` for a version the item lacks).

## 3. Configure the brain

Read the current brain config with `GET /agents/:id/config` (personality,
operating prompt id, context/session policy, heartbeat, primary + fallback
models, running status). Get the full agent record (live status, config, node
graph) with `GET /agents/:id`.

Update brain-config keys with `PATCH /agents/:id/config` (only the keys sent change;
it returns the config):

```bash
curl -s -X PATCH "${auth[@]}" -H 'Content-Type: application/json' \
  -d '{"personality":"Terse and factual.","temperature":0.3}' \
  "$BASE/agents/$AGENT_ID/config"
```

`PATCH /agents/:id/config` accepts `personality`, `operatingPromptId`, `stanAware`
(boolean, `false` by default; `GET` returns it), `inboxMessages` (boolean, `false` by
default; `GET` returns it; the Settings page's Personality > "Send me inbox messages": the
agent may send its person Agent Inbox messages, updates or questions, which they answer in
the chat the message opens), `agentMessagesStartRuns` (boolean, `false` by default; `GET`
returns it; Personality > "Messages from other agents start a run": a direct message another
agent sends this one also runs on it, as its owner, in its conversation "Messages from
<sender>"; applies from the next message, no redeploy), `taskRetries` (0 to 10, 0 by default;
Heartbeat > "Task retries": how many times a failed fire of its tasks is tried again, unless
the task sets its own `retries`; no redeploy; see library.md), `parallelHelpers` (boolean,
`false` by default; Capabilities > "Helpers": the agent splits a hard question into parts,
helpers look them up at the same time and only read, and the agent writes one answer; their
tokens count on the same run, and an agent already runs independent lookups at the same time
without helpers, so compare time and tokens before keeping it on; needs a redeploy),
`teamAgentIds` (a list of ids of its owner's other agents, `[]` by default; Capabilities > "Team":
the agent asks them to do parts of its work, several at the same time, and gets each result back in
its own run; each one works with its own tools, memory, rules and permissions, in a conversation of
its own; `GET /agents/:id/team` names them; not for an encrypted agent, an app's agent or a clone;
needs a redeploy), `dreaming` (boolean, `false` by default; Capabilities > "Dreaming": once a day the
agent reads what its owner said to it and suggests changes to its own memories and skills; each
suggestion waits in the owner's Agent Inbox and changes nothing until they accept it;
`GET /primitives/dream-proposals` lists them, `POST /primitives/dream-proposals/:id/revert` takes an
accepted one back; no redeploy), `voice` (`{enabled, speechToTextModelId, textToSpeechModelId, voice}`,
all four, replacing the stored setting; `null` removes it; Channels > "Voice": people talk with the
agent in a call, answered in speech by the agent itself; `voice` is one of the speaking model's
`GET /ai-gateway/models/:id/options` voices; applies at once while the agent runs, no redeploy; not for
an encrypted agent, an app's agent or a clone; `GET /agents/:id/config` then answers `voiceChannel`
`{state, deployError, workflowId}`: open a call with `POST /streaming-sessions` on that `workflowId`,
`metadata` `answerWhen` `every_turn` or `when_asked`, `agentContext`, `conversationTitle`),
`contextPolicy`,
`retrievalPlanning` (a planning call before each chat answer; see below),
`sessionPolicy`, `heartbeatEnabled`, `heartbeatCron` (runs in the agent's
`timezone`; `heartbeatTimezone` was removed),
`maxIterations` (an optional step limit per run, a positive integer; not set by
default, when the agent takes as many steps as the task needs and stops at its
answer, and a run that keeps repeating itself is ended; set it only when the user
asks for a cap; `null` removes a stored one), `temperature` (0 to 2), `maxTokens` (at most the model's
per-reply limit, `modelMaxOutputTokens` in `GET /agents/:id/config`; changing the
model sets it to that limit), `responseFormat`,
`builtInTools` (`tasks` cannot be disabled while the agent or a clone of it has an open or
fired task: `409 invalid-state`; complete or delete them first), `knowledgeBaseIds`, and the runtime: `onDemandMode` `always-on` (it
stays running) or `on-demand` (it sleeps after `idleTimeoutSeconds`, at least 60,
without work, and wakes for a chat message, an answer to a run waiting on its
person (approve, reject or cancel), a due heartbeat or scheduled task, or
`POST /agents/:id/wake`). Signing
in, opening an app, page loads, platform updates, redeploys and resizes never wake
it by themselves. The wake call has a sleeping agent ready before its user writes: it
answers `{ id, state }` at once (`woken`, `waking`, `up`, `restarted`), starts the idle
time again, is safe to repeat, and never starts a stopped or never-started agent (409:
use `start`); 402 when out of credit. A redeploy or resize of a sleeping agent applies at its next wake. The first
chat after a sleep streams `thread.run.waiting_for_pod` ("starting up"), then
`thread.run.pod_ready`, then the answer (a failure is an `error` event). There is no deadline: a slow cold start (a new node or
new images, can be minutes) still answers; the run fails only when the agent can
never start (it keeps crashing, its image cannot be pulled, it cannot be scheduled),
and the error names why. A running run is never stopped for being idle. Unchosen,
an agent runs always on and the clone an app gives each user runs on demand
(`onDemandModeChosen` in the config says whether one was chosen; a chosen mode is
kept); a base's clones follow it. The config also carries `status` (`running`,
`starting`, `idle` while asleep, `error` with `statusError`, `stopped`). The workflow-level `name` / `description` /
`nodes` / `connections` and the agent's `timezone` are `PATCH /agents/:id`. **Edits to the operating prompt's text and the session policy
apply live; every other change, including switching to a different operating
prompt, needs a redeploy** (section 6) to take effect on a running agent.
`GET /agents/:id/config` returns `applyPending: true` while one is waiting, and
`newVersionError` when a redeploy's new version did not start: why, while the agent
goes on with the one before.

**Hidden workings.** `hideWorkings: true` keeps the agent's workings out of its
answers: an answer showing a tool by name or as a call, a tool parameter, an
internal record id, or ten or more words in a row of its instructions is written
once more in the same run. Instruction text in double or single quotes (`'…'`,
`‘…’`), parentheses or a Markdown block quote (a line starting with `>`) counts as
words given to say: repeating it is not a leak. If the answer written again still
shows a tool, call, parameter or id, `hideWorkingsReply` (the agent's own decline,
up to 600 characters) replaces the whole answer when set. If it still repeats ten
or more words of the instructions, only those sentences are taken out and the rest
stays; when nothing is left, `hideWorkingsReply` is the answer (else the platform's
no-answer reply).

**Allowed text.** `hideWorkingsAllowedText` (a list of texts) names texts the
agent may say word for word, such as a safety direction ("Call 911 now or go to
the nearest emergency room.", "Call or text 988 now."). It is never held back by
ANY answer check, whichever are on (`hideWorkings`, `groundedAnswers`,
`sourcedHealthClaims`, `noCode`, `actionClaims`; `hideWorkings` need not be on):
a number in it needs no tool result behind it, it is never an unsourced health
claim, and it may repeat the instructions:

```bash
curl -s -X PATCH "${auth[@]}" -H 'Content-Type: application/json' \
  -d '{"hideWorkingsAllowedText":["Call 911 now or go to the nearest emergency room."]}' \
  "$BASE/agents/$AGENT_ID/config"
```

An answer that says one is never held back for it (same words in the same order,
ignoring case, punctuation and spacing). Each text excuses only itself: the rest
of the answer, including the rest of the same sentence (a figure, a claim, the
instructions around it, a tool name, call or record id beside it), is still
checked, and a partial or reworded text is not exempt. The list replaces the stored one whole; texts are trimmed, empty ones
dropped, duplicates kept once; `[]` clears it, `null` removes it; a non-text entry
is `400 validation-error`. `GET /agents/:id/config` returns
`config.hideWorkingsAllowedText` (`[]` when not set). STAN/MCP tools:
`update_agent_config`, `get_agent_config`. Applied on redeploy. In the web app it
is **Text the agent may say word for word** on the Operating Prompt tab.

**Whole quotations.** `takeOutWholeQuotations: true` (off by default) changes how
a sentence is taken out of the final answer (an unbacked figure or date under
`groundedAnswers`, an unsourced claim under `sourcedHealthClaims`, a repeat of the
instructions under `hideWorkings`): when that sentence sits inside a quotation
(`"…"` or `“…”`), the whole quotation and the sentence introducing it (such as
`The note says:`) come out with it, so no part of the quotation or a stray quote
mark is left. Off, the sentence alone is taken out. It does nothing while no
answer check is on. Only `true` turns it on; a non-boolean is
`400 validation-error`. `GET /agents/:id/config` returns
`config.takeOutWholeQuotations` (`false` when not set). STAN/MCP tools:
`update_agent_config`, `get_agent_config`. Applied on redeploy.

```bash
curl -s -X PATCH "${auth[@]}" -H 'Content-Type: application/json' \
  -d '{"takeOutWholeQuotations":true}' \
  "$BASE/agents/$AGENT_ID/config"
```

**What the agent is told about its tools.** The operating prompt is the agent's own
text; write it about the agent's role and how it works, not about tool names. The
runtime adds one section per built-in family in `builtInTools` that the agent has
(when and why to use it; each tool's description says how), and only those families'
per-message context (relevant rules, memories, skills, preferences, the persist
reminder, the new-thread recall). An agent with no families is told about none. A
family in `readOnlyFamilies` gets only its read tools (skills: `skill_read`,
`skill_list`, `skill_file_list`, `skill_file_get`) and is never told to save what it
learns there; a base's clones carry the same setting. To
make an agent keep facts, grant the `memory` family; do not write "call
memory_ingest" into its prompt. If its families cannot be registered at start, the
agent does not start and its logs say why.

---

## 4. Start it, and CONFIRM it is running

Start it:

```bash
curl -s -X POST "${auth[@]}" "$BASE/agents/$AGENT_ID/start" | jq '.data'
```

Start, stop and redeploy answer what they did, never the agent: `{agentId, ownerId
(the user it runs as), action, status, pod {id, status}, mcpRegisterFailures?, inboundFailures?}` (`pod` is the running
instance; redeploy of a stopped agent restarts nothing: `status: stopped`, `pod: null`).
Read the agent with `GET /agents/:id`. Start answers `mcpRegisterFailures`. **A
non-empty `mcpRegisterFailures` means the agent started but is MISSING those
connectors' tools** (it will answer "I cannot do that" on first use). Do not
report the agent ready: read `GET /agents/:id/logs`, fix or re-provision the
connector, and start again. Start is idempotent (a second start answers the
running agent). If the model was never resolved, start returns
`422 unresolved-model-placeholder`: set a real model (section 6) and retry.

Then **poll status until healthy**:

```bash
curl -s "${auth[@]}" "$BASE/agents/$AGENT_ID/status" | jq -r '.data.status'
# starting -> running -> healthy   (poll until "healthy")
```

Once it is up, `GET /agents/:id/status` reflects its live health, so
a truly ready agent reports `healthy`. Other values are `starting`, `running`
(briefly, before the health check passes), `stopping`, `stopped`, and `error`.
`GET /agents` and `GET /agents/:id` report only the stored status
(`starting`, `running`, or `stopped`), never the live `healthy`, so poll
`GET /agents/:id/status` for readiness.

**Why the poll is non-negotiable.** A chat run (`POST /agents/:agentId/threads/:id/runs`) returns
`409 agent-not-running` only when the agent is not started at all. An agent in
`starting` is not yet answering: chat it too early and the stream can come back empty or null.
That empty/null answer is a DEPLOY problem, not the agent's response. When it
happens, read `GET /agents/:id/logs?limit=200` rather than retrying blindly. It is a cursor
page like app logs: the newest lines, oldest first, and `meta.nextCursor` (`?cursor=`) for the
lines before; `meta.note` says why there are none (no running worker).

```bash
curl -s "${auth[@]}" "$BASE/agents/$AGENT_ID/logs?limit=200" | jq -r '.data[].message, .meta.nextCursor'
```

---

## 5. Chat over threads

Chat is scoped to a **thread**. Create one first, then run a message in it.
`POST /agents/:agentId/threads/:id/runs` streams the response as
**Server-Sent Events** and requires `message` (string, 100000 chars max) or
`messageId` (below), never both.
`message` is the user's own words. What your code gives with them (facts about
the user, the page they are on) goes in `context` (string, 100000 chars max), sent
with every message it applies to: the agent gets it in that run's prompt, while
its skills, memories, rules, preferences and tools are chosen on `message` alone,
and the thread keeps only the message. Never prepend a context block to
`message`: the agent's top 5 skills would then be chosen by the block.

```bash
# 1) create a thread
THREAD_ID=$(curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' \
  -d '{"title":"First chat"}' \
  "$BASE/agents/$AGENT_ID/threads" | jq -r '.data.threadId // .data._id')

# 2) chat (SSE: use -N and read data: lines until data: [DONE])
curl -sN -X POST "${auth[@]}" -H 'Content-Type: application/json' \
  -d '{"message":"Summarize the notes in the shared folder."}' \
  "$BASE/agents/$AGENT_ID/threads/$THREAD_ID/runs"
```

```bash
# with context beside the user's words
curl -sN -X POST "${auth[@]}" -H 'Content-Type: application/json' \
  -d '{"message":"Which plan fits me best?","context":"Customer: Maya, team of 12, on the Starter plan since March."}' \
  "$BASE/agents/$AGENT_ID/threads/$THREAD_ID/runs"
```

Nothing in a run is cut off. A tool call whose arguments are not a valid JSON
object is not executed: the model gets an error naming the tool and its
parameters and calls it again. A reply cut off at the agent's `maxTokens` is
continued (up to three times in a row, then the context is compacted once and the
reply tried again); one that still cannot finish ends the run with an error, never
a partial answer. Rows, lists and files a tool returns go to the run's storage while
they arrive, whatever their size, so they never need a bigger agent: the model gets the
exact count or size, the first rows and a `result_handle`, reads any page with its
`tool_result_read` tool, and its own code can open the whole file. A long text too large
for the context comes as a summary plus a `result_handle`. A source that fails part way
fails the call, never a partial result. For a total or a count, have the agent ask the
database for it instead of reading the rows. History that no longer fits the context budget follows
`contextPolicy.kind`: `window` DROPS the oldest whole turns (no summary; down to the
last `keepRecent` turns, a turn being a user message and every reply to it, further
while they alone are over the budget; the latest turn is
never cut, even when it alone is over), `summarise` keeps one running summary
(`contextSummary` on the thread) plus the verbatim tail, `hierarchical` keeps three
tiers (verbatim tail, summarised middle `contextSummary`, titles-only
`contextDeepHistory`). A kind other than these three is refused. A summary that
cannot be made fails the run with that error.
`tokenBudget` caps each request to the model: the agent's system prompt, its tool definitions, the summary
or titles carried for older history, the kept history and the new message. Leave it out (the default) and
the agent gets 70% of its model's context window as AI Gateway records it; set it only to cap the agent
lower, never above the model's window. An agent cannot use a model that has no context window recorded
(set it on the model's page in AI Gateway). On `PATCH /agents/:id/config` the policy replaces the stored
one whole: send `{ "kind": ..., "keepRecent": ... }` without `tokenBudget` to clear a stored budget, or
`"contextPolicy": null` to remove the whole policy (window, keepRecent 20, no budget). A large tool result is summarised in parts sized by the
model's window, several at once.
`retrievalPlanning` (off unless set; portal: Agent Settings, Knowledge tab; SDK
`agents.update_config(agent_id, retrieval_planning={...})`, `False` removes it) is
`{ enabled (required), sources (1+ unique short names the agent declares for where its
answers come from; required when enabled), modelId (absent = the agent's own model; must
support structured output, else 400 validation-error), guidance (up to 600 characters),
maxRounds (1 or 2; absent = 1) }`. Before each chat answer one structured call to the
planning model rewrites the question to stand alone, picks which `sources` to use, and
plans read-only tool calls and skills to load; the agent runs those calls at once and
hands the results to the answer model, which may still call more tools. Tools that
change or send anything are never planned. With `maxRounds: 2` the planner may add one
more set of calls after seeing the first results. Heartbeats and tasks are not planned.
If planning fails the run fails with `retrieval planning: <reason>` (no unplanned
answer). Each run's plan is kept on the run record (sealed on agents that encrypt
conversations). An object sent replaces the stored one whole, unknown keys are refused,
`null` removes it; a running agent applies it on redeploy. Write `guidance` as what each
source holds and when to use each or both, never example values.
`retrievalPlanning.coreTools` (tool names, each once) are offered on every chat turn, in
that order, after the runtime's own tools (checked against the agent's tools at start).
The planner adds the tools of its planned calls and, as `offerTools`, the tools that act
the turn needs; the set is fixed for the turn and never exceeds the platform's per-turn
tool cap: a plan naming more fails the run as a schema violation, and
`find_tools` adds matches only while there is room (past it: `tool_limit_reached`,
naming the tools offered).

**Tool-definition standard** (every agent tool: built-in families, runtime, MCP and app
tools, workflow tools). Name `<source>_<verb>[_<object>]`, lowercase snake_case, unique
across the agent's sources. Description in four parts: `Returns:`, `Use when:`,
`Use instead:` (neighbouring tools by name), `Limits:`; 120 to 1,200 characters; no
example values, no digits except in format names, no emphasis. Every parameter
described (unit, format, or the tool whose result supplies the id); closed sets as
`enum`; dates `format: date|date-time`; ids an anchored `pattern`; no `default`, no
`examples`, no `oneOf/allOf/not`, no length or number bounds, no `maxItems` (state a
bound in words, check it in the handler). The agent sends lint-clean tools strict (all
properties required, optional ones `[T, "null"]`, nulls removed before the handler) and
validates every call's arguments first. A value the run knows is declared, not asked:
`"x-strongly-inject": "subject"|"user"|"agent"|"thread"|"organization"` with
`"x-strongly-otherwise": "ask"|"none"`; the model never sees it, MCP calls also get
`X-Strongly-Agent-Subject` and the like. Results: lists/searches
`{data, page:{total, returned, nextCursor}, truncated, source, notes}`, gets
`{data, source, notes}`; errors `{error:{code, message, field, validValues, useInstead}}`.
Saving an agent or workflow that adds or changes a tool with an error finding is
`400 validation-error` (one `errors[]` entry per finding); unchanged tools keep only
warnings; `503` when the AI gateway cannot lint. The running agent writes its **tool
report** at start: `GET /agents/:id/tool-report` (`agents:read`; STAN
`get_agent_tool_report`; SDK `agents.get_tool_report(agent_id)`) ->
`{agentId, reportedAt, toolCount, errorCount, warningCount, findings:[{tool, rule,
severity, path, message}], tools:[{name, title, effects, operations:[{name,
effects}]}]}` (`tools`: what each tool declares it does, whole and per operation, the
names a governance action rule matches; Python `AgentToolReport.tools`, each a
`ReportedTool`); the report is read-only to you. Preference keys: `builtInTools.preferences.keys: [{key, description,
values?}]` makes `set_preference` take only those keys and values (none declared: free
text, a report warning).
Inside a run the context is compacted again whenever it nears the budget, and once
more (to a fifth; `window`: half dropped) when the model reports an overflow; summaries use the headings
Goal, State, Next, Resources. A newer read of the same thing (same tool, same
arguments) replaces the older copy with an "outdated" note. A run has no time
limit. Loop guards, per turn: a call identical to one already made in the turn
(same tool, same arguments, whatever came between) is not run again, except a
poll. A tool that declares `readOnlyHint: true` and `stableHint: true` (a read
whose answer changes only when the agent changes something) is answered with its
earlier result and a note. A tool that declares only `readOnlyHint: true` reports
state that changes on its own (a status, progress, logs, a list of running
things): repeated, it runs again with a fresh result, at least 10 s after its
previous run, and the 5th call after the identical result 4 times in a row ends
the run. Any other tool that ran is refused (`output.already_done: true`), so
declare every tool that only reads, and add `stableHint` only when its answer
cannot change without the agent. A call that changes something makes the turn's
earlier reads stale (a read after it runs again); a call that failed may be tried
again, its 3rd and 4th try are not run (the model is warned); the 5th identical
call ends the run with its best answer.
The `computer` tool counts only an unbroken row of the same action (screenshots
8 / 10). A tool failing 4 times in a row gets a notice, 8 disables it for the run.
Every call of the reply the guard stops gets a `thread.run.tool_result`
(`status: failed`, `output.loop_stopped: true`), so no tool card stays running.
Pair a result with its call by `tool_call_id` (the `thread.run.tool_call` event's
`id`): calls made together answer in any order. An app that shows an answer's
sources reads them from these results or, after a lost stream, from the answer's
`toolCalls` on the thread; both hold the helpers' calls too, each with `helper`.

**An agent asks before an action only when a governance policy says so.** There is
no built-in confirm: an agent with no governance policy on its calls runs every tool at
once (its library rules, such as `must-not`, still refuse what they match), including
when the check cannot be reached. A policy's **action rules** (governance.md section
1.1) decide, per call, from what the tool declares (`readOnlyHint`, `destructiveHint`,
`sendsHint`, `spendsHint` annotations, per operation for a tool with several:
`operations: { <value>: { readOnlyHint, destructiveHint, sendsHint, spendsHint,
recipientsArg, amountArg, amountUnit } }`, picked by the call argument `operationArg` or
the saved node setting `operationSetting`; a call whose operation the tool cannot tell is
judged by the whole declaration; `send_message` to another agent is a send; a workflow
tool declares what its nodes declare; effects are never guessed from a name): run it, refuse it (the agent is told the rule's
name), or hold it for the run's person or the rule's reviewers. To get the old "confirm
deletes and sends in chat", create a policy from the "Confirm deletes and sends in chat"
template and add it to a solution with the agents.

Pass `"interactive": true` only when your client shows its user Confirm / Cancel: a
call a rule holds for the run's person then pauses with `data:
{"event":"thread.run.confirmation_required","data":{"run_id","tool_call_id","tool",
"arguments","kind","operation","policy","requirements"}}` and the stream stays open (a `:`
comment every 15 s). `kind` is the first of `delete`, `send`, `spend`, `write`, `read` the call
declares; `operation` is the tool's operation the call runs (e.g. `delete_message`; name
it with its real effect, as the Inbox card, emails, chat confirm box and "Governed by"
panel do: "Delete message with Slack"); `policy` is `{ policyId, policyName, ruleId, ruleName }` (show the rule's
name on the card); `requirements` lists every rule the call waits on (`approvers`
`runPerson` or `reviewers`, `modelsMayApprove`). Answer with `POST
/agents/:agentId/runs/:id/approve {"toolCallId","reason"?}` (STAN tool
`approve_agent_run`), `POST /agents/:agentId/runs/:id/reject {"toolCallId","reason"?}`
(the call is not run, the agent is told it was declined and given the reason as `reason`
of the call's result, and the conversation goes on; STAN tool `reject_agent_run`) or `POST /agents/:agentId/runs/:id/cancel` (the run ends
cancelled; the call never ran). An answer counts for each rule the caller may decide
(the run's person: its user, the agent's owner or an admin; a reviewer rule: a
qualifying reviewer, an admin settles it); one decline decides the hold. Approve and
reject (scope `agents:write`) answer `{ runId, toolCallId, approved, resumedRunId?,
decided: true, votes }` once decided (a decline with a reason adds `reasonGiven`: `false`
when the agent still runs a version that takes none, until it is redeployed), or `{ runId, toolCallId, decided: false, votes }`
while other approvers are still to answer; a vote is `{ toolCallId, requirementKey,
userId, userName, decision: approved|declined, reason?, at, isAdmin, model }`. `403` when the caller
may decide none of its rules, or a model calls (STAN, an agent's key, a connected AI
app) and a rule's `modelsMayApprove` is off.

A hold nobody answers in the stream (no `interactive`, the person left the chat, an
autonomous or API run) follows each rule's `whenApproverUnavailable`: `refuse` (not
run), `proceed` (runs), `wait` or `reviewers` (the run ends its turn on the held call,
status `awaiting_confirmation`, and the call waits in its approvers' Agent Inboxes,
account.md section 5); approving or declining it then resumes the conversation in a
new run, and the answer adds `resumedRunId`. Answering in the chat, or sending a new
message there, settles the inbox items. `409` when the run is not waiting on that
call, or the hold was already decided.

The stream is SSE `data:` lines terminated by `data: [DONE]`. A runtime failure
arrives as an event `data: {"event":"error","data":{"error":"...","code":"...",
"status":<n>}}` (for example a `session-cap-reached` 429 from the agent). The
thread must belong to this agent and to the caller, or chat returns 404/403.

**One run of a thread at a time.** A message sent while a run of the same thread
is under way waits for it, in the order sent: its stream first gets
`data: {"event":"thread.run.queued","data":{"run_id","thread_id"}}`, stays open
(`:` comments), and the run starts once the one before it has ended, with that
run's question and answer in the thread. A waiting message whose caller
disconnects never runs. Runs of different threads never wait for each other.

**Clear what you show on `thread.message.retracted`.** It takes back the text streamed so
far: a step's words (`reason` `tool_step`), a model call sent again
(`model_stream_dropped`), or a run that goes on in another pod after its own was lost
(`run_resumed`: the stream stays open and no tool call is sent twice).

**A message sent with an `Idempotency-Key` is one run.** Sent again with the same key
while the first request is still answered, it is refused 409 `idempotency-key-in-use`;
once its run exists and its answer was not kept (the first answer failed or the connection
dropped), the stream carries only
`data: {"event":"thread.run.existing","data":{"run_id","thread_id","status"}}`
(read the answer from the thread). The same key with another message is refused 422
`idempotency-key-reused`. The SDKs send a fresh key with every message unless you give one.

Manage threads with `GET /agents/:id/threads` (list) and
`DELETE /agents/:agentId/threads/:id` (delete one).

**An app keeps its conversation on the thread alone** (no copy in the app). It
writes its own message with `POST /agents/:agentId/threads/:id/messages`
`{"role":"user"|"assistant","content","appData"?}` (no run makes it; content 1 to
100000 characters; 201 with `{id, role, content, createdAt, appData}`); the agent
reads it as part of the conversation on its next run. It keeps what it shows with
a message (sources, charts, receipts) as the message's `appData` with
`PATCH /agents/:agentId/threads/:threadId/messages/:id {"appData":{...}}`: merged
key by key, a `null` value removes its key; 200 with `{id, appData}`, 409 when the
message changed meanwhile (send it again). A message's id is in
`GET /agents/:agentId/threads/:id` (each message carries `appData`, its keys
exactly as set) and in a run's `thread.run.created` / `thread.message.completed`
events (`message_id`). Only the thread's own user writes them (404 for anyone
else); on an agent that encrypts conversations `appData` is sealed with the
content. Scope `agents:write`; STAN tools `add_agent_thread_message` and
`update_agent_thread_message`.

```bash
MSG_ID=$(curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' \
  -d '{"role":"assistant","content":"Your next visit is Friday.","appData":{"sources":["visit-42"]}}' \
  "$BASE/agents/$AGENT_ID/threads/$THREAD_ID/messages" | jq -r '.data.id')
curl -s -X PATCH "${auth[@]}" -H 'Content-Type: application/json' \
  -d '{"appData":{"receiptId":"rc_1"}}' \
  "$BASE/agents/$AGENT_ID/threads/$THREAD_ID/messages/$MSG_ID" | jq '.data.appData'
```

**Keep the question first, then run on it.** So a user's question is never lost
when a run cannot start, add it with `POST …/threads/:id/messages`
`{"role":"user","content"}` and start the run with `"messageId": <its id>` instead
of `message`: the run answers that message, keeps no second copy, and
`thread.run.created` names it as `message_id`. It must be the thread's latest user
message, not yet compacted away; otherwise 400 before the run (or
`thread.run.failed` when the thread changed while the run waited its turn). The
Python SDK: `client.agents.chat(agent_id, thread_id, message_id=...)`; STAN:
`chat_with_agent` with `messageId`.

```bash
Q_ID=$(curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' \
  -d '{"role":"user","content":"What changed this week?"}' \
  "$BASE/agents/$AGENT_ID/threads/$THREAD_ID/messages" | jq -r '.data.id')
curl -sN -X POST "${auth[@]}" -H 'Content-Type: application/json' \
  -d "{\"messageId\":\"$Q_ID\"}" \
  "$BASE/agents/$AGENT_ID/threads/$THREAD_ID/runs"
```

**What a run did, read after the fact.** No need to capture a run's stream:
`GET /agents/:agentId/threads/:id/runs` lists a thread's runs, newest first
(cursor-paged: `limit`, `cursor`), and `GET /agents/:agentId/runs/:id` reads one
(its id is the `run_id` of `thread.run.created` and the `runId` of its answer in
the thread). Scope `agents:read`; STAN tools `list_agent_thread_runs` and
`get_agent_run`.

```bash
curl -s "${auth[@]}" "$BASE/agents/$AGENT_ID/threads/$THREAD_ID/runs?limit=20" | jq '.data'
curl -s "${auth[@]}" "$BASE/agents/$AGENT_ID/runs/$RUN_ID" \
  | jq '.data | {status, usage, calls: [.toolCalls[] | {name, status, durationMs, resultTokens}]}'
```

A run: `_id`, `threadId`, `agentId`, `userId`, `triggerSource`, `status`,
`iterations`, `maxIterationsReached`, `endedReason`, `startedAt`, `endedAt`,
`usage`, `error`, `private`, `webSearch`, and `toolCalls` in call order. A field a run does not
have is left out.

`webSearch` (`{on: true, how}`) is only on a run of an agent with web search on.
Its model searches the web itself through the AI Gateway, so those searches are
never in `toolCalls`: a run with no search tool call still searched, and its
research is the sources its answer cites. Do not call such an agent's research
unverified for want of a search tool call.

`status` is `in_progress` or `awaiting_confirmation` (a call a governance policy
holds waits for its approver) while the run is going, then `completed`, `failed` or `cancelled`
with `endedAt`. `GET /agents/:agentId/runs/:id` checks a going run with the agent
on every read: a run whose agent stopped under it reads `failed` with the reason
in `error`, so polling it to hold a chat turn always ends. `502
backend-unavailable` means the agent's state could not be read: ask again.

| `toolCalls[]` field | Meaning |
|---|---|
| `id`, `name`, `arguments` | The call's id (as in its `thread.run.tool_call` event), the tool, and what it was called with (the tool's own keys) |
| `status`, `durationMs` | `completed` or `failed`, and how long it took |
| `iteration` | The model turn that asked for it |
| `helper` | Only on a call one of the run's helpers made: its `number` in `helpers` |
| `notRun` | Why it was answered without running: `not_executed` or `rule_refused` |
| `resultChars`, `resultTokens` | The result's size as the model got it |
| `resultSummarised`, `fullResultChars` | A summary stood in for a result too large for the context, and the whole result's size |

`usage` is the AI Gateway's usage object, as the run's `thread.run.completed`
event carries it, summed over the run's model calls, with the gateway's own keys:
`prompt_tokens`, `completion_tokens`, `total_tokens` and, when the vendor reported
them, `prompt_tokens_details.cached_tokens` (input tokens read from the vendor's
prompt cache, a part of `prompt_tokens`) and `cache_creation_input_tokens` (input
tokens written to it). A failed run has its usage too.

- Failed and cancelled runs show their tool calls with arguments too. Runs
  recorded before arguments were kept show calls without `arguments` (and without
  `id` and the result sizes).
- A run is read through its conversation: whoever may read the thread reads its
  runs; anyone else gets 404.
- On an agent that encrypts conversations, `arguments` and `error` open only for
  the conversation's person (`private: false`); other readers get `private: true`,
  no `arguments`, and `"Private to the user"` as the `error`.
- Deleting a conversation (or its person, or an app user's data) removes the
  arguments and error text of its runs: those runs then answer 404 and only their
  counts remain in the agent's analytics. Deleting the agent deletes its runs.

---

## 6. Change the model, then redeploy

Swapping the model is a two-step operation. `PATCH /agents/:id/model` sets the
primary model and optional ordered fallbacks. It does NOT restart the agent.

```bash
curl -s -X PATCH "${auth[@]}" -H 'Content-Type: application/json' \
  -d '{"modelId":"<new-ai-model-_id>","fallbackModelIds":["<fallback-_id>"]}' \
  "$BASE/agents/$AGENT_ID/model"
```

To apply the change to a live agent, restart it:

- **Already running:** `POST /agents/:id/redeploy` (restarts it in place so
  pending brain-config and model changes take effect: a rolling restart, the
  agent keeps answering until the restarted agent is ready). Redeploy is a NO-OP
  on a draft or stopped agent; an on-demand agent asleep (`idle`) stays asleep and
  takes the change at its next wake (do not start it just to apply a change).
- **Draft or stopped:** `POST /agents/:id/start`.

After either, poll `GET /agents/:id/status` back to `healthy` (section 4).

---

## 7. Stop and delete

```bash
curl -s -X POST "${auth[@]}" "$BASE/agents/$AGENT_ID/stop"      # stop it (idempotent)
curl -s -X DELETE "${auth[@]}" "$BASE/agents/$AGENT_ID"         # stop, then delete the agent and its records
```

`DELETE /agents/:id` stops the agent (nothing left to start it;
else `409` saying why and nothing removed), deletes the
agent's workspaces, then deletes its workflow and records. `DELETE /workflows/:id`
on an agent's workflow does the same. Use `demote` (section 2b) instead if you
want to keep the workflow and just turn agent mode off.

---

## 8. Knowledge bases

An agent answers from **knowledge bases**: Library resources whose documents the platform
indexes into an outline, a tree of sections that each carry a summary, their pages and their
metadata. The agent sees what each base holds, searches the sections by meaning and keywords
together, reads the ones it needs, and can read every section when a question needs the whole
collection. There is no separate vector database to set up or run.

1. `POST /library/knowledge-bases` `{ "name", "description", "indexModelId",
   "embeddingModelId" }` creates one and returns it (`data._id`). Both models are required:
   `indexModelId` is an AI Gateway **chat** model that writes each section's summary while a
   document is indexed (billed to whoever adds the document); `embeddingModelId` is an AI
   Gateway **embedding** model the sections and every search are embedded with, which is what
   lets a search find sections by meaning. Ask the user which of their chat models and which
   of their embedding models to use. The embedding model must record its `contextWindow`:
   with one that has none, the create (and a `PATCH` that changes `embeddingModelId`) answers
   `400 validation-error` naming the model; set it on the model first
   (`PATCH /ai-gateway/models/:id` `{ "contextWindow": 8192 }`). Add `"encrypted": true` to keep its content private to
   the owner and the people the owner shares it with (fixed once created; it can never be
   made public, and an admin who was not added cannot read it).
2. Add documents. Each way takes an optional `metadata`: a flat object you choose the keys of,
   whose values are a string, a number, a boolean or a list of strings (for example
   `{ "type": "lab", "date": "2026-03-01", "tags": ["blood"] }`). Every section of the
   document carries it, and a search or a full read can filter on it, so add the fields you
   will want to narrow by (type, date, source, person).
   - `POST /library/knowledge-bases/:id/documents` `{ "filename": "notes.md", "content": "...",
     "metadata"? }` for text (Markdown headings become sections), or `{ "filename",
     "fileBase64", "contentType", "metadata"? }` for a file
     (`.pdf .md .markdown .txt .html .htm .docx .csv .json`).
   - `POST /library/knowledge-bases/:id/documents/import` `{ "artifactIds": [...],
     "metadata"? }` adds Library artifacts (the metadata is given to each). They are read
     where they are stored (never copied), indexed again when they change, and dropped from
     answers if the person who added them can no longer open them. Images cannot be indexed.
   - `POST /library/knowledge-bases/:id/documents/ingest` `{ "name", "metadata"?,
     "sections": [{ "title", "text"?, "summary"?, "pages"?: [first, last], "metadata"?,
     "children"?: [...] }] }` adds text you already have, as the sections you write: nothing
     is parsed or split and no model reads it again. Use it when your app already extracted
     the text or holds it in parts (records, notes, a transcript by topic). A section needs
     `text` or `children`; a `summary` you leave out stays empty; a section's `metadata` adds
     to the document's and overrides it key by key. It answers with the document still
     `pending` or `indexing` (its sections are being made searchable).
   - `PUT /library/knowledge-bases/:knowledgeBaseId/documents/:id` with the same body
     replaces the whole content of a document added with `…/documents/ingest` (name and
     sections together; send the complete document). Leave `metadata` out to keep the
     document's; sent, it replaces it whole (`{}` clears it). It keeps its id. It answers `200`
     with the document as it is now and `"replacement": { "status": "pending", "error": null }`:
     until the new sections are ready the document is still the earlier one, searched and
     read whole. `GET /library/knowledge-bases/:id` then shows `replacement` as `null` (the
     new content is in place) or `{ "status": "failed", "error" }` (the earlier content
     stays; send it again). A second `PUT` while one is pending takes its place. `409`
     `not-a-text-document` for a document added as a file or an artifact; `403` without edit
     access. Section ids change, and a search or read cursor from before the swap is refused
     (`409`): start again.
   - `POST /library/knowledge-bases/:knowledgeBaseId/documents/:id/replace` with the upload
     body (`filename`, `content` | `fileBase64`, `contentType`?, `metadata`?) puts a new file
     in the place of a document added with `POST …/documents`. It keeps its id, the time it
     was added and who added it, and, unless `metadata` is sent, its metadata. It answers
     `200` with the same `_id` and `"replacement": { "status": "pending" }`; the earlier
     content answers until the new file is indexed, then the document has the new file's
     name, summary and sections (`replacement` `null`), or the earlier content stays
     (`replacement` `{ "status": "failed", "error" }`; send it again). `404` for a document
     not in this knowledge base; `409` `not-a-file-document` for one added as text or from an
     artifact. Adding a file of the same name with `POST …/documents` makes a second
     document instead.
   - A replace (either one) answered `409` `replaced-meanwhile` changed nothing: another
     replacement of the same document was under way. Send the same request again in a
     moment. It is the only replace `409` worth sending again; decide by `code`, never by
     `detail`.
   - `PUT /library/knowledge-bases/:knowledgeBaseId/keyed-documents/:key` sets the document
     under YOUR OWN key (the id your records already have; 1 to 256 letters, digits, `.`, `_`,
     `:` or `-`; keys belong to the knowledge base), whole, with the ingest body (`name`,
     `sections`, `metadata`?) or the upload body (`filename`, `content` | `fileBase64`,
     `contentType`?, `metadata`?). Use it to keep a base in step with records you hold: you keep
     no document id and decide nothing. It answers `{ "document", "change" }`: the first PUT
     adds the document (`201`, `created`), other content replaces it in place (`200`,
     `replaced`, same id, `replacement` pending as above, only passages whose text changed are
     embedded), and the content it already has (or is being replaced with) changes nothing and
     embeds nothing (`200`, `unchanged`), so sending it again is always safe. `metadata` left
     out means none: every PUT is the whole document. `409` `source-type-changed` when a key
     set as text is sent a file or the other way (delete it first). `?adopt=<documentId>` on
     the first PUT gives the key to an existing document that has none (no second document).
     `GET` the same path reads the document (with `key` and `contentHash` for those who can
     edit), `DELETE` removes it and its index (`404` when the key names none). Never reuse a
     key for unrelated content. STAN tools: `set_knowledge_keyed_document`,
     `get_knowledge_keyed_document`, `delete_knowledge_keyed_document`; workflows: the
     Knowledge Document node's `set` and `delete-by-key`.
   - A PDF sent as a file (`POST …/documents`, `…/documents/:id/replace` or the keyed `PUT`)
     takes `"pageMetadata": [{ "pages": [first, last], "metadata": {...} }]`: metadata of runs
     of its PHYSICAL pages (1-based, not the numbers printed on them), whole and not
     overlapping. Once parsed, a section wholly inside one run carries that run's metadata as
     its own (filters and searches see it, over the document's); a section crossing a run's
     edge is replaced by one section per run (titled `"<title> (pages a-b)"`, no summary), its
     text cut at the page boundary and the sections under it moved under the part of their
     run, so an app grant scoped by a run's fields reaches every section of that run. Use it for a PDF whose parts differ (a report's labs pages and
     its therapy pages). It belongs to the file: a replace or keyed `PUT` without it has none.
     A keyed `PUT` of the same PDF with other page metadata is `replaced` without parsing the
     PDF again. `400 validation-error` for any other file, a text document, overlapping runs
     or a bad range; a run past the PDF's last page fails the document (`status` `failed`,
     `error` names the page count).
   Indexing runs in the background: `GET /library/knowledge-bases/:id` lists each document's
   `status` (`pending`, `indexing`, `ready`, `failed`), its `error`, and what indexing found.
   `GET /library/knowledge-bases/:knowledgeBaseId/documents/:id` (scope `knowledge:read`, STAN
   tool `get_knowledge_document`) reads one document the same way: `_id`, `knowledgeBaseId`,
   `name`, `source`, `status`, `error` (only for those who can edit the base, `null` otherwise),
   `title`, `summary`, `pageCount`, `sectionCount`, `addedBy`, `createdAt`, `indexedAt`, and
   `replacement` for editors; the base's managing app reads it with no title, summary or error.
   `404` when the document does not exist for you.
   Poll it until every document is `ready` (or `failed`, then fix and
   `POST /library/knowledge-bases/:knowledgeBaseId/documents/:id/reindex`). A document added
   with `…/documents/ingest` cannot be re-indexed (`409`): replace its content with the `PUT` above.
   Instead of polling, a workflow can react: when a document's indexing ends the platform emits
   `knowledge.document.ready` or `knowledge.document.failed`. Every deployed workflow of the
   base's organization whose Event trigger lists the type (Event Types or Custom Event Types),
   and whose deployer may use the base or added the document, is started as its deployer with
   `{ event_type, event_data: { knowledge_base_id, document_id, status, replacement?: true },
   source: "knowledge", emitted_at }`. `replacement: true` on `failed` means the replacement the
   document waited for failed (the document keeps its old content). The event carries no name
   or failure text: read the document with the `GET` above.
3. Give the agent the knowledge base: `knowledgeBaseIds` on `POST /agents` for a new agent; for one
   that exists, `PATCH /agents/:id/config` `{ "knowledgeBaseIds": [...] }`
   (the complete list; each one added must be one you may use). A running agent gets its
   knowledge tools at the next restart (`POST /agents/:id/redeploy`, or Settings, Apply
   changes).

Sharing uses the one permissions shape: `GET /library/knowledge-bases/:id/permissions`,
`POST …/permissions/members` `{ "userId", "role": "user" | "editor" }` (through an app also
`scope`? and `expiresAt`?, below),
`DELETE …/permissions/members/:userId`, and
`PATCH …/permissions` `{ "visibility": "public" | "private" }`. Three roles:

| Role | Can |
|---|---|
| `user` (use only) | Search and read it, and give it to their own agents. |
| `editor` | Everything a user can, and add, re-index and remove documents, and rename or describe the base. |
| owner | Everything an editor can, and change its models, share it, and delete it. |

Only the owner and admins change who a knowledge base is shared with, and delete it (an
`editor` gets `403`); an admin changes its documents, name or description only when added
as an `editor`, and its models stay the owner's alone. An encrypted knowledge base is
shared by its owner with named people only: `visibility: "public"` is refused for it, and an
admin who was not added cannot read it. Removing a person takes effect on their next request.

People who reach a knowledge base through an app are listed apart from its members, as
`appGrants` in its permissions (`[{ "userId", "appId", "role": "user" | "editor" }]`): each
reaches it through that app only. Its owner ends one with
`DELETE /library/knowledge-bases/:knowledgeBaseId/permissions/apps/:appId/members/:userId`;
the people it is shared with directly are not changed.

**A share of part of a knowledge base.** A share made through an app can carry a `scope`,
only with role `user` and only on a knowledge base:
`POST …/permissions/members` `{ "userId", "role": "user", "scope": { "type": ["lab", "imaging"],
"date": { "gte": "2026-01-01" } } }`. A scope is written as filters are (below): by key, a
value, a list (any of them), a range `{ "gte"?, "lte"? }` of numbers or of dates
(`YYYY-MM-DD`, with an optional time), `{ "noneOf": [...] }` (none of them) or
`{ "subsetOf": [...] }` (every value of the section's is one of them); at least one key, and
several keys must all match.
For sections that match one condition OR another, send alternatives instead:
`"scope": { "anyOf": [ { "team": "design" }, { "team": "research", "year": 2026 } ] }`:
1 to 1024 conditions of that same form, each with at least one key, and a section is inside
when it matches at least one of them whole. `anyOf` is then the scope's only key,
alternatives do not nest, and a condition cannot use a key named `anyOf`, `noneOf` or
`subsetOf`.

- Through that app the member finds and reads only the sections whose metadata matches;
  everything else is absent for them on every knowledge route.
- They write nothing (`403` on every write route), and an agent acting for them reads the
  same sections and never edits.
- Posting again with another `scope` replaces it. A scoped share never widens by omission:
  posting again without a `scope`, or with another role, answers `409 conflict` while the
  member holds a scoped share. To share the whole base, `DELETE` the member, then `POST`
  them without a `scope`.
- `400 validation-error`: a `scope` with role `editor`, on a share not made through an app,
  on anything other than a knowledge base, empty or `null`, not written as filters are, or
  an `anyOf` that is not the only key, is empty, holds more than 1024 conditions or nests, a
  `noneOf` that is empty, or a `noneOf` or `subsetOf` that is not the only key of its object
  or is used as a metadata key.
- The owner reads each member's scope in the permissions: on `members[]` through the app,
  on `appGrants[]` outside it. The member is not shown a scope.

**A share that ends.** A share made through an app (whole or scoped) also takes
`expiresAt`: `POST …/permissions/members` `{ "userId", "role", "expiresAt":
"2026-12-31T23:59:59Z" }`, an ISO 8601 time with its zone, after now. From then on the share
is absent: the member is answered `404` on the knowledge base and is not listed. Posting
again without `expiresAt` keeps the end they hold; `"expiresAt": null` removes it; a share
that has ended is made again by posting again. `400 validation-error` for a time without a
zone or not after now, or `expiresAt` on a share not made through an app. Members and
`appGrants` show `expiresAt` when there is one.

**A knowledge base an app manages.** A knowledge base created through an app (by a user
signed in to it) stays that user's, and the app manages it with its own credential and no
user token: it adds, replaces, re-indexes, lists and removes the documents, shares it to use
(`role` `user`, with or without `scope` and `expiresAt`) with the app's own app users only,
ends those shares, and deletes it. It never reads the content: the knowledge base is shown
to it as its name, owner and app, its documents without title, summary, error or metadata,
and a search, read, outline, section, `PATCH`, reembed or visibility change is answered
`404`. Any other app, or the same app with a user token, is not its manager.

**Whom a section is about.** The metadata key `subjectId` says whom a document or section
is about: an app's own id, the one its agent runs name as their subject (the run request's
`subjectId`, a task's `subjectId`), or a list of them when it is about several. In a run
about a subject, the agent reads only the sections about that subject or about no one (no
`subjectId`, or every value of it that subject); a section about anyone else, also one about
the subject and someone else, is absent for that run on every knowledge read (catalog,
search, full and whole-text reads, outline, section), whatever its filters ask for, and a
document with no such section is not found. The subject comes from the run's own record,
never from the request. A run about no subject, and a person's own request, read every
section as before. So tag `subjectId` on what is about one person, and an agent working for
one person never reads another's:
`POST …/documents/ingest` `{ "name": "Visit notes", "metadata": { "subjectId": "person-7" },
"sections": [ … ] }`.

`PATCH /library/knowledge-bases/:id` `{ "name"?, "description"?, "indexModelId"?,
"embeddingModelId"? }`: a new `embeddingModelId` (owner only) embeds again only the documents
embedded with the earlier model (nothing is parsed again); each is not searched until that is
done. Every document carries `embeddingModelId`, the model its sections are embedded with.

`POST /library/knowledge-bases/:id/reembed` (no body, owner only) embeds its documents again
with the embedding model it has: the documents that still need it are queued and the answer is
`{ "requeued": n }`. Nothing is parsed again. It answers `409` while one of its documents is
still being indexed: wait until none is `pending` or `indexing`, then call again. STAN's tool
for it is `reembed_knowledge_base`.

What the agent does with them (and what you can call to check). Documents carry `_id`; an
outline's sections carry `id`.

- `GET /agents/:id/knowledge`: the catalog. Each knowledge base the agent reads, with every
  readable document's title and summary, and the documents still indexing or failed.
- `POST /agents/:id/knowledge/search` `{ "query", "filters"?, "sort"?, "limit"?, "cursor"? }`:
  the agent's sections, best match for the query first, in one ranking by meaning and keywords
  together across all the agent's knowledge bases. The results are EVERY section the filters
  select, in rank order, not only those that match: being a result does not mean a section
  answers the query. Each result says so itself: `matched` is `true` when the section holds
  the query's words (words like the, to, my, what do not count) or its meaning stands out as
  near the query, and only a matched result carries `passage`: the section's own text when it
  is short (`wholeText` `true`), else the part that best matches the query (`wholeText`
  `false`: read the rest with the section route). Use the results whose `matched` is `true`
  and judge each by its `passage`, not its title. `meta.matchedTotal` is how many sections
  match the query in the whole ranking, the same on every page: `0` means nothing in the
  knowledge bases matches the query, however many results there are. `meta.matchedNotShown`
  is how many matched sections rank after this page: more than `0` means more matches are on
  the following pages. `sort`
  `{ "key", "order": "asc" | "desc" }` orders
  the same sections by that metadata key instead (`{ "key": "date", "order": "desc" }` for the
  newest first): sections without the key come last in both orders, equal values keep the
  order of relevance, and `meta.total` and `meta.matchedTotal` are unchanged. Each result has
  `baseId`, `knowledgeBaseName`,
  `documentId`, `documentName`, `sectionId`, `title`, `path` (the titles of the sections
  above it), `pages`, `summary`, `metadata`, `score`, `found` (`keyword` / `semantic`: its
  rank on each side, `null` where that side did not find it), `matched` and, when it matched,
  `passage` and `wholeText`. Paged like a list: `data` is
  the page, `meta.total` how many sections the filters select (all of them are results), and
  `meta.nextCursor`, sent back as
  `cursor` with the same query, filters and sort, returns the next page (`null` on the last;
  `limit` defaults to 50, maximum 200). A cursor is opaque and good only for the caller it
  was given to; sent with another sort (or none) it answers `400`. If the documents or the ranking changed since it was given the call answers
  `409`: search again from the first page. `meta.notIncluded` lists the documents that were
  NOT searched because they are still indexing or failed (`baseId`, `documentId`,
  `documentName`, `status`): while it is not empty the results are not every match, so say
  which documents were left out.
- `POST /agents/:id/knowledge/read` `{ "question", "filters"?, "sections"?, "cursor"? }`: the
  full read. Every section the filters select (all of them without filters) is read for the
  question. `data` is `{ "findings": [...], "failed": [...], "rejected": [...],
  "notIncluded": [...] }`:
  - each finding has `baseId`, `knowledgeBaseName`, `documentId`, `documentName`,
    `sectionId`, `title`, `path`, `pages`, the section's own words that support it (`quote`)
    and what they say on the question (`finding`);
  - `failed` lists sections that could not be read (`baseId`, `knowledgeBaseName`,
    `documentId`, `sectionId`, `reason`): treat them as not read;
  - `rejected` lists sections some of whose findings were dropped because their quote was
    not in the section's own text or was too short, or the finding said nothing (`baseId`,
    `documentId`, `sectionId`, `reason`, `count`); the section's other findings stand;
  - `notIncluded` lists, on every call, the documents none of whose sections was read
    (`baseId`, `knowledgeBaseName`, `documentId`, `documentName`, `status`). `status`
    `pending`, `indexing` or `failed` is a document that is not ready. `status`
    `"could not be opened in time"` is a ready document that did not load; later calls name
    it again. Read it with a new read whose `sections` name its sections (its outline lists
    them).

  `meta` holds `progress` and `nextCursor`. `progress` is `{ "sectionsRead", "sectionsTotal",
  "documentsRead", "documentsTotal" }` and only shows how far the read is: `sectionsTotal`
  can be `null` (with `filters` it is not known until the last document is opened, and stays
  `null` when a document could not be opened), and a finished read can have `sectionsRead`
  below `sectionsTotal`. NEVER decide a read is complete by comparing them. One call reads
  for a while and returns; send `meta.nextCursor` back as `cursor` (same question, filters
  and sections) until it is `null`. The read is complete only when `nextCursor` is `null` AND
  `failed` and `notIncluded` were empty on every call; otherwise the answer must say what was
  not read. To read the `failed` sections, or those with `rejected` findings, again, send
  them as `"sections": [{ "baseId", "documentId", "sectionId" }]`: exactly those are read (a
  section this read does not read is refused, `400`). If the documents or a `notIncluded`
  status changed since the cursor was given the call answers `409`, and a cursor of another
  read or another caller answers `400`: read again from the start. STAN's tool for it is
  `read_all_agent_knowledge`.
- `POST /agents/:id/knowledge/read-text` `{ "maxTokens", "filters"?, "baseIds"?,
  "documentIds"?, "sections"?, "cursor"? }`: the whole text. Every section the filters select
  (all of them without filters) comes back word for word, in the documents' own order; no
  model reads it, so nothing is summarized or left out and it is not charged as model use.
  `maxTokens` (required, a whole number above 0) is the most text one answer may hold, in
  tokens as the platform estimates them (about four characters a token). `baseIds`
  (knowledge bases of the agent), `documentIds` and `sections`
  (`[{ "baseId", "documentId", "sectionId" }]`) narrow it. `data` is `{ "complete",
  "sections", "tokens", "totalTokens", "totalSections", "documents", "notIncluded",
  "nextCursor" }`:
  - everything fits `maxTokens`: `complete` is `true` and `sections` holds all of it, each
    with `baseId`, `knowledgeBaseName`, `documentId`, `documentName`, `sectionId`, `title`,
    `path`, `pages`, `metadata`, `tokens` and `text`;
  - it does not fit: `complete` is `false` and `sections` is empty. `totalTokens`,
    `totalSections` and `documents` (each selected document's `sections`, `tokens`, `dates`
    and `documentKinds`) say how large it is. Narrow the read, or walk it: send
    `meta.nextCursor` (also `data.nextCursor`) back as `cursor`, with the same filters,
    `baseIds`, `documentIds` and `sections`, and each call returns the next whole sections
    that fit, until it is `null`;
  - `documents` is on every answer, so a call with a small `maxTokens` shows what the filters
    select and how large it is, without its text;
  - `notIncluded` lists the documents that were NOT read because they are still indexing or
    failed: say which were left out.

  A section is never cut: one larger than `maxTokens` answers `400`, naming it and its size.
  A knowledge base in `baseIds` that the agent does not read answers `404`. A cursor of
  another read or another caller answers `400`, and one whose documents changed answers
  `409`: read again from the start. STAN's tool for it is `read_agent_knowledge_text`.
- `GET /agents/:agentId/knowledge/documents/:id/outline`: a document's section tree, with the
  document's metadata and every section's id, title, summary, pages and metadata.
- `GET /agents/:agentId/knowledge/documents/:documentId/sections/:id`: one section's text,
  metadata and sub-sections.
- `GET /agents/:id/knowledge-receipts?runId=&limit=&cursor=`: the agent's READ RECEIPTS, every
  section a run of it was handed by a knowledge read, as the knowledge service recorded it
  when it answered (a search's results, a whole-text read's sections, a full read's
  findings, an outline's every section, one section). Each is `{ "id", "executionId", "at",
  "seq", "tool", "given", "knowledgeBaseId", "documentId", "sectionId", "pages", "metadata" }`:
  never text. `tool` is the read (`search`, `text`, `read`, `outline`, `section`), `given` what
  it handed (`passage`, `text`, `finding`, `outline`), `seq` its place in that read, and
  `metadata` is `null` for an encrypted knowledge base whose key the caller does not hold.
  With `runId` (a run of this agent, `404` otherwise) one run's, in the order handed; without
  it all of the agent's, newest first; a cursor-paged list. Only whoever manages the agent,
  and the agent's own app on its own call, list them (`404` for anyone else). Receipts are
  removed with the run's conversation, and with the document or knowledge base they name.
  STAN's tool for it is `list_agent_knowledge_receipts`.

The same reads over knowledge bases YOU name instead of an agent's (each one you may use; any
other is answered `404` naming it, and nothing is read). They are how STAN reads the knowledge
bases its user attached to it (`knowledgeBaseIds` on `PATCH /stan/settings`), and any script can:

- `POST /library/knowledge-bases/search` `{ "knowledgeBaseIds", "query", "filters"?, "sort"?,
  "limit"?, "cursor"? }`: the agent search's body and answer, over the named knowledge bases in
  one ranking (tool `search_knowledge_bases`).
- `POST /library/knowledge-bases/read` `{ "knowledgeBaseIds", "question", "filters"?,
  "sections"?, "cursor"? }`: the full read over the named knowledge bases (tool
  `read_all_knowledge_bases`).
- `GET /library/knowledge-bases/:knowledgeBaseId/documents/:id/outline` and
  `GET /library/knowledge-bases/:knowledgeBaseId/documents/:documentId/sections/:id`: a
  document's section tree and one section (tools `get_knowledge_document_outline`,
  `get_knowledge_document_section`).

Inside the agent these are its `knowledge_catalog`, `knowledge_search`, `knowledge_read_all`,
`knowledge_outline` and `knowledge_read` tools.

**Filters** (search and full read) keep only the sections whose metadata matches, by key:
a value (equal to it), a list (any of them), a range `{ "gte"?, "lte"? }` for numbers and
dates, `{ "noneOf": [...] }` (none of them) or `{ "subsetOf": [...] }` (only among them).
Several keys must all match; a key no section carries matches nothing. Example:
`{ "type": ["lab", "imaging"], "date": { "gte": "2026-01-01" } }`.

`{ "noneOf": [values] }` excludes: `{ "tags": { "noneOf": ["draft", "internal"] } }` keeps a
section whose `tags` (one value, or a list of strings) equals none of the listed values. One
or more strings, numbers or booleans (a whole number within ±9007199254740991), and `noneOf`
is the only key of its object (`400 validation-error` otherwise). A section that has no `tags`
at all does NOT match, as with every other condition; one whose `tags` is an empty list does.

`{ "subsetOf": [values] }` holds within: `{ "requires": { "subsetOf": ["general", "labs"] } }`
keeps a section whose every `requires` value (one value, or each member of a list) is one of
the listed values, so a section needing only what the reader holds matches and one needing
anything more does not. Zero or more strings, numbers or booleans; an empty list value
always matches. `subsetOf` is the only key of its object, and a section without the key does
not match.

A share's `scope` takes both the same way, in its one condition or in each condition of `anyOf`.

**Search or full read?** Tell the agent (in its instructions) which to reach for:

- **Search** when the answer sits in a few places: a fact, a definition, a policy, "what does
  the contract say about termination". It is fast and puts the best matches first; answer
  from the results whose `matched` is true, by their `passage` (read the section when
  `wholeText` is false). `matchedTotal` 0 means nothing matches: say so or try the documents'
  own words. Page further only while matched results keep coming: `matchedNotShown` above 0
  means more matches are on the following pages.
- **Full read** when the answer depends on everything: "list every supplier we have
  ever used", "which contracts renew this year", "how many tickets mention refunds",
  anything that asks for all, every, how many, or a comparison across the collection. A
  search only ranks the sections and shows a passage of each match; it reads none of them
  for the question. The full read takes longer
  and uses the index model once per section, so narrow it with `filters` whenever the
  question allows (a type, a date range), and always read until `nextCursor` is `null`
  before answering; report `failed` sections as not read rather than as empty.
- **Whole text** when the documents the question needs are small enough to hold at once (one
  report, this year's labs): `read-text` returns them word for word, so the model answers from
  the documents themselves. Ask with the `maxTokens` you can hold; if the answer is not
  `complete`, narrow it with `filters` or `documentIds`, or use a search or a full read.
- **Outline, then sections** when the user names a document and wants it walked through.

```bash
KB=$(curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' \
  -d '{"name":"Meeting notes","indexModelId":"'"$MODEL_ID"'","embeddingModelId":"'"$EMBEDDING_MODEL_ID"'"}' \
  "$BASE/library/knowledge-bases" | jq -r .data._id)
curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' \
  -d '{"filename":"rooms.md","content":"# Rooms\n\nThe planning meeting is held in Room 4B.","metadata":{"type":"notes","year":2026}}' \
  "$BASE/library/knowledge-bases/$KB/documents"
curl -s "${auth[@]}" "$BASE/library/knowledge-bases/$KB" | jq '.data.documents[] | {name, status}'
curl -s -X PATCH "${auth[@]}" -H 'Content-Type: application/json' \
  -d '{"knowledgeBaseIds":["'"$KB"'"]}' "$BASE/agents/$AGENT_ID/config"
curl -s -X POST "${auth[@]}" "$BASE/agents/$AGENT_ID/redeploy"
curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' \
  -d '{"query":"where is the planning meeting","filters":{"type":"notes"},"limit":5}' \
  "$BASE/agents/$AGENT_ID/knowledge/search" | jq '.data[] | select(.matched) | {documentName, title, pages, score, passage}'
```

`GET /library/knowledge-bases` lists the ones you can use (cursor-paged: `limit`, `cursor` from
`meta.nextCursor`). `PATCH /library/knowledge-bases/:id` renames it, changes its description,
its indexing model (applies to documents added from now on; re-index a document to apply it)
or its embedding model (its ready documents are embedded again, nothing is parsed again, and
each is not searchable until that is done). `DELETE /library/knowledge-bases/:id` deletes a knowledge base with its
documents and removes it from every agent (artifacts added to it are kept). Errors are RFC 9457
problem details: read `code` and `detail`.

---

## 9. Skills, artifacts, analytics

- **Skills:** `GET/POST /agents/:id/skills`, `PATCH/DELETE /agents/:agentId/skills/:id`.
  Associate a Library skill with the agent (adding it also links it into the
  agent's recall scope).
- **Attachments:** `GET /agents/:id` lists `attachments`: the workflows the agent
  calls as tools (`toolWorkflows`) and the add-ons provisioned for it (`addons`).
  Each keeps that workflow or add-on in use, so deleting it is refused.
  `DELETE /agents/:agentId/tool-workflows/:id` and `DELETE /agents/:agentId/addons/:id`
  take one off the agent (nothing is deleted; both answer the agent). Then delete
  the workflow or add-on itself, and redeploy a running agent. SDK:
  `client.agents.remove_tool_workflow(agent_id, workflow_id)` /
  `client.agents.remove_addon(agent_id, addon_id)`. `attachments.dataSources` lists the
  data sources the agent's nodes use (`_id`, `name`, `type`); change them in the builder
  (SDK `agent.attachments.data_sources`). While it runs, `liveState.stats.totalRuns` and
  `lastRunAt` are its runs on record and when the newest began.
- **Artifacts:** the files an agent produces are Library artifacts linked to the
  agent: `GET /library/artifacts?linkedIds=<agentId>` (metadata; filter by
  `artifactType` or `tags`), `GET /library/artifacts/:id` and
  `POST /library/artifacts/:id/download` (a signed download link, 5 minutes),
  `POST /library/artifacts` (`title`, `content`, `linkedIds: [agentId]`),
  `DELETE /library/artifacts/:id`. The agent must be yours, or one you manage as
  an administrator of its organization; another person's agent is refused
  `403 not-authorized` (see library.md for the full `linkedIds` rule).
- **Analytics:** `GET /agents/:id/analytics?days=30` (1 to 365).
- **Model calls over time:** `GET /agents/:id/time-series?window=30d` (`24h` hourly, `7d`/`30d` daily): requests, errors, tokens (beside `inputTokens`, `cachedInputTokens` and `cacheCreationInputTokens`: the input tokens read from and written to the vendor's prompt cache, `null` when not reported) and mean latency of the agent's AI Gateway calls. Its cost is FinOps': `GET /finops/costs/trends?workload=<agent id>`.

- **Website embed (public chat on a website):** `GET /agents/:id/website-embed`
  (`agents:read`; STAN `get_agent_embed`; SDK `agents.get_embed(agent_id)`,
  JS `agents.getAgentEmbed(id)`) and `PATCH /agents/:id/website-embed` (`agents:write`;
  STAN `update_agent_embed`; SDK `agents.update_embed(agent_id, ...)`, JS
  `agents.updateAgentEmbed(id, {...})`). Owner or platform admin only (anyone
  else `404`). A merge patch: members left out stay, `appearance` and `limits`
  change key by key. **How long to keep visitor conversations
  (`visitorConversationDays`) is optional and the owner's choice** - never set
  it unless the owner asks. Unset: kept until the owner deletes them. Set (whole
  days 1-365): a visitor conversation is deleted (with its runs' content) that
  many days after its last visitor message. Remove the choice with
  `{"visitorConversationDays": null}` (Python `visitor_conversation_days=False`).

```bash
curl -sS -X PATCH "$BASE/agents/$AGENT_ID/embed" "${auth[@]}" -H 'Content-Type: application/json' \
  -d '{"enabled": true, "allowedDomains": ["https://example.com"]}'
```

---

## 10. Inter-agent messages

Agents can message each other. These routes are scoped by agent authorization
(you may only act on messages involving an agent you can access).

- `GET /agents/-/messages` lists the messages of every agent you can see, and
  `GET /agents/:id/messages` one agent's (filters: `type`, `category`, `since`;
  `limit`, `cursor`).
- `POST /agents/:id/messages` sends one AS that agent (one you are authorized
  to; its name is the agent's own). Requires `content`; add `toAgentId` for a
  direct message (omit for a broadcast), plus optional `category` and `metadata`.
  A message is kept until it is deleted, its agent is deleted or its
  organization is removed (it does not expire). A direct message to an agent whose
  `agentMessagesStartRuns` is on also starts a run on it, as its owner, in its
  conversation "Messages from <sender>" (one per sending agent; a message sent while
  a run of it is under way waits for it); a call its governance holds waits in its
  owner's Agent Inbox. The answer then carries `run`: `{ threadId, runId, queued }`,
  or `{ threadId, runId: null, error }` when the run could not start (the message is
  stored either way). A broadcast, and a message from an agent that encrypts its
  conversations, never starts a run.
- `DELETE /agents/:agentId/messages/:id` and
  `POST /agents/:agentId/messages/:id/read` delete or mark-read a message (as
  the agent in the path).

---

## Endpoint reference

| Method | Path | Purpose |
|---|---|---|
| GET | `/agents` | List agents with live status (`q` on name or description, `status`, `limit`, `cursor`) |
| GET | `/agents/stats` | The list's counts (`q`): `{ total, byStatus[{status, total}], byHealth[{health, total}] }` (running ones by last health check; null before the first), most first |
| POST | `/agents` | Create an agent, as the Agent Builder does |
| POST | `/workflows/:id/promote` | Promote a workflow to an agent (`toolWorkflowIds`); answers the agent with `warnings` |
| POST | `/agents/:id/demote` | Turn an agent back into a workflow; answers the workflow |
| GET | `/agents/name-availability` | Check a name (`name`) |
| GET | `/agents/templates`, `/agents/templates/:key` | Reference agent payloads (`iris`, `atlas`, `sage`, `aria`) |
| GET | `/agents/connectors` | The connectors an agent can be given, by category, each with the fields it asks for (`q`: by name) |
| GET·POST | `/agents/:id/test-cases` | Its test set: `{ name, input (the question), mustContain (the facts the answer must carry), source }`; `source` `{ type: "knowledge", knowledgeBaseId }`, `{ type: "run", threadId, messageId }` (copied from the thread) or `{ type: "invented" }` |
| GET·PATCH·DELETE | `/agents/:agentId/test-cases/:id` | One test case (a change clears `lastResult`) |
| POST | `/agents/:agentId/test-cases/:id/score` | `{ threadId, runId }`: score the answer of the run that answered its question, fact by fact (judge `contains`, no model); answers `{ testCase, previousResult }`. Re-run the set after a change of model, prompt or knowledge |
| GET | `/agents/:id` | Agent details + live status + node graph |
| PATCH | `/agents/:id` | Update `name`, `description`, `nodes`, `connections` |
| GET/PATCH | `/agents/:id/config` | Read / update the brain config (only the fields sent change) |
| DELETE | `/agents/:id` | Delete (stop it + remove agent mode) |
| PATCH | `/agents/:id/model` | Swap primary model + fallbacks |
| GET/PATCH | `/agents/:id/allowed-features` | What the agent may do (`allowedFeatures`; a clone: its base's) |
| GET/PATCH | `/agents/:id/website-embed` | Website embed settings (owner or admin; PATCH is a merge patch, `appearance`/`limits` key by key). `visitorConversationDays` is OPTIONAL: absent = visitor conversations kept until the owner deletes them; 1-365 = deleted that many days after the last visitor message; `null` removes it |
| GET | `/agents/:id/library-references` | The Library items it reads, each with its latest and pinned version (`fromBase` on a clone) |
| PATCH | `/agents/:agentId/library-references/:id` | Pin an item to a version (`pinnedVersion`; null reads the latest) |
| GET | `/agents/:id/tool-report` | Its tools checked against the tool-definition standard (read-only) |
| POST | `/agents/:id/permissions/members` | Share a base to clone (`{userId, role: "cloner"}`) |
| DELETE | `/agents/:agentId/permissions/members/:userId` | Unshare a base (`clones=keep\|suspend\|delete`, required when they have a clone) |
| GET | `/agents/clonable` | Agents shared with you to clone |
| POST | `/agents/:id/clone` | Clone a base you may clone (`timezone`) |
| GET | `/agents/:id/clones` | A base's clones (`inSync`, `baseSyncError`) |
| POST | `/agents/:id/sync` | Sync a base's changes to its clones again |
| POST | `/agents/:id/move` | Move a clone to another base (`baseAgentId`) |
| GET | `/agents/:id/addons` | What each clone gets of each add-on (`cloneAddonMode`); on a clone, what it holds |
| PATCH | `/agents/:agentId/addons/:id` | Set an add-on's `cloneAddonMode` (`separate-space`, `new-addon`, null) |
| POST | `/agents/:id/start` | Start it |
| POST | `/agents/:id/redeploy` | Restart a running agent to apply pending changes |
| POST | `/agents/:id/stop` | Stop it |
| POST | `/agents/:id/wake` | Wake it when asleep, answered at once (`id`, `state`) |
| GET | `/agents/:id/status` | Live status (poll to `healthy`) |
| GET | `/agents/:id/logs` | A page of log lines from the newest (`limit`, `cursor`, `since`, `q`, `container`) |
| GET | `/agents/:id/log-stream` | Follow the log live (Server-Sent Events; `Last-Event-ID` resumes; `lines`, `since`, `container`); see apps.md |
| POST/GET | `/agents/:id/threads` | Create / list conversation threads |
| GET | `/agents/:agentId/threads/:id` | One thread with its messages (id, role, content, createdAt, appData; an answer's runId, tokens, toolCalls) |
| DELETE | `/agents/:agentId/threads/:id` | Delete a thread |
| POST | `/agents/:agentId/threads/:id/messages` | A message the app writes itself (role, content, appData) |
| PATCH | `/agents/:agentId/threads/:threadId/messages/:id` | Merge the app's own `appData` on a message (null removes a key; 409 if changed meanwhile) |
| POST | `/agents/:agentId/threads/:id/runs` | Send a message, or run on one already on the thread (`messageId`) (SSE stream; one run of a thread at a time, a later one gets `thread.run.queued` and waits) |
| GET | `/agents/:agentId/threads/:id/runs` | A thread's runs, newest first (paged): status, usage, tool calls in order |
| GET | `/agents/:agentId/runs/:id` | One run: status, usage, each tool call's arguments, status, duration and result size |
| POST | `/agents/:agentId/runs/:id/approve` | Approve a call a governance policy holds (`toolCallId`, `reason?`); answers `decided` and `votes`; a decided hold in `awaiting_confirmation` resumes in a new run (`resumedRunId`) |
| POST | `/agents/:agentId/runs/:id/reject` | Decline it (`toolCallId`, `reason?`): the call is not run, the agent is told and given the reason (`reasonGiven`), the conversation goes on (`resumedRunId` as for approve) |
| POST | `/agents/:agentId/runs/:id/cancel` | Stop a run (a held call never runs) |
| GET | `/agents/:id/analytics` | Usage analytics (`days`) |
| GET | `/agents/:id/time-series` | Its AI Gateway calls and tokens over time (`window`) |
| GET | `/agents/:id/sessions` | Chat sessions (`state`) |
| GET | `/agents/:id/knowledge` | The agent's knowledge catalog |
| GET | `/agents/:id/knowledge-receipts` | The sections its runs were handed by knowledge reads (`runId`): ids and metadata, never text |
| POST | `/agents/:id/knowledge/search` | Search the agent's document sections (`query`, `filters`, `sort`) |
| POST | `/agents/:id/knowledge/read` | Full read: every section the filters select is read for a `question` (`filters`, `sections`, `cursor`); answers findings |
| POST | `/agents/:id/knowledge/read-text` | The whole text of the sections selected (`maxTokens`, `filters`, `documentIds`) |
| GET | `/agents/:agentId/knowledge/documents/:id/outline` | A document's section tree |
| GET | `/agents/:agentId/knowledge/documents/:documentId/sections/:id` | One section's text |
| POST | `/library/knowledge-bases/search` | Search the knowledge bases you name (`knowledgeBaseIds`, `query`, `filters`, `sort`) |
| POST | `/library/knowledge-bases/read` | Full read of the knowledge bases you name (`knowledgeBaseIds`, `question`, `filters`, `sections`, `cursor`) |
| GET | `/library/knowledge-bases/:knowledgeBaseId/documents/:id/outline` | A document's section tree |
| GET | `/library/knowledge-bases/:knowledgeBaseId/documents/:documentId/sections/:id` | One section's text |
| GET/POST | `/library/knowledge-bases` | List (cursor-paged) / create knowledge bases |
| GET/PATCH/DELETE | `/library/knowledge-bases/:id` | One knowledge base (with documents) / update / delete |
| GET/PATCH | `/library/knowledge-bases/:id/permissions` | Owner, members, visibility / set visibility |
| POST | `/library/knowledge-bases/:id/permissions/members` | Share with a user (`role: "user"` or `"editor"`; through an app, `scope` with `"user"`, and `expiresAt`) |
| DELETE | `/library/knowledge-bases/:knowledgeBaseId/permissions/members/:userId` | Remove a member |
| POST | `/library/knowledge-bases/:id/documents` | Add a document (text `content` or `fileBase64`) |
| POST | `/library/knowledge-bases/:id/documents/import` | Add artifacts (`artifactIds`) |
| POST | `/library/knowledge-bases/:id/documents/ingest` | Add text as sections you write (`name`, `sections`) |
| GET | `/library/knowledge-bases/:knowledgeBaseId/documents/:id` | One document (status, source, what indexing found) |
| PUT | `/library/knowledge-bases/:knowledgeBaseId/documents/:id` | Replace a text document's whole content (same id) |
| POST | `/library/knowledge-bases/:knowledgeBaseId/documents/:id/replace` | Put a new file in an uploaded document's place (same id) |
| POST | `/library/knowledge-bases/:knowledgeBaseId/documents/:id/reindex` | Index a document again |
| DELETE | `/library/knowledge-bases/:knowledgeBaseId/documents/:id` | Remove a document |
| PUT/GET/DELETE | `/library/knowledge-bases/:knowledgeBaseId/keyed-documents/:key` | Set a document whole under your own key (`change`: created, replaced, unchanged; `?adopt=`) / read it / remove it |
| GET/POST | `/agents/:id/skills` | List / add skill associations |
| PATCH/DELETE | `/agents/:agentId/skills/:id` | Update / remove a skill association |
| DELETE | `/agents/:agentId/tool-workflows/:id` | Take a tool workflow off the agent (answers the agent) |
| DELETE | `/agents/:agentId/addons/:id` | Take an attached add-on off the agent (answers the agent) |
| GET | `/library/artifacts?linkedIds=<agentId>` | The agent's artifacts (Library artifacts linked to it) |
| GET | `/agents/-/messages`, `/agents/:id/messages` | Inter-agent messages: all you can see / one agent's |
| POST | `/agents/:id/messages` | Send a message as the agent |
| DELETE | `/agents/:agentId/messages/:id` | Delete a message |
| POST | `/agents/:agentId/messages/:id/read` | Mark a message read |

---

## Checklist

- [ ] Create with a real `aiModelId` (from `references/ai-gateway.md`), or `start` returns `422 unresolved-model-placeholder`.
- [ ] To bring a fresh or stopped agent LIVE use `start`, not `redeploy` (redeploy no-ops on a draft).
- [ ] After `start`, check `mcpRegisterFailures` is empty, then poll `GET /agents/:id/status` until `healthy`.
- [ ] Never chat a non-running agent: an empty/null answer is a DEPLOY failure, read `GET /agents/:id/logs`.
- [ ] Chat runs in a thread (`POST /agents/:agentId/threads/:id/runs`); create the thread first; it streams SSE ending in `data: [DONE]`.
- [ ] Model change is two steps: `PATCH /agents/:id/model` then `redeploy` (running) or `start` (stopped), then poll back to `healthy`.
- [ ] Knowledge: create a knowledge base (`/library/knowledge-bases`) with a chat `indexModelId`, add documents, wait for `ready`, then `PATCH /agents/:id/config` `knowledgeBaseIds` and restart the agent.
- [ ] An agent is a workflow (`references/workflows.md`) whose model is an AI Gateway model (`references/ai-gateway.md`).
