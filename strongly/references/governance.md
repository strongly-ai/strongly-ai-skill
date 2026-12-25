# Governance

Strongly **governance** is how an org states what must be true before a resource
ships and proves it stayed true. Three things make it up:

- **Policies** are the rules (stages and gates) that apply to given resource
  types (models, apps, workflows, and more).
- **Solutions** are resources put through governance: gates get submitted,
  reviewed, and either pass, fail, or are waived, with **evidence** files
  attached as proof. An **enforcement check** turns that state into a
  deploy allow/deny.
- **Guardrails** are AI Gateway content rules (PII, jailbreak, toxicity) that
  block or modify a model's inputs and outputs at inference time.

Read this when the task is: authoring or editing a policy, running a resource
through its gates, approving or waiving a gate, downloading evidence, checking
whether a resource is allowed to deploy, or configuring guardrails on a gateway
model.

**Auth** follows the two-context rule in `SKILL.md`: outside Strongly send
`X-API-Key` to `$HOST/api/v1`; inside Strongly the bearer is auto-injected on
`$STRONGLY_API_URL/api/v1`. `$BASE` is whichever applies. Set once (outside
Strongly):

```bash
BASE="$HOST/api/v1"; auth=(-H "X-API-Key: $STRONGLY_API_KEY")   # see SKILL.md
# Inside Strongly (a workspace, app or job): BASE="$STRONGLY_API_URL/api/v1"; auth=()   # signed in as you, no key
```

Scopes: `governance:read` / `governance:write` on `/governance/*`;
`guardrails:read` / `guardrails:write` on `/ai-gateway/guardrails` and `/ai-gateway/models/:id/guardrails`. Every JSON response is
the standard envelope (see `SKILL.md`: `data` on success, problem details `detail`/`code` on failure); the sole
exception is the evidence download (section 3), which streams raw file bytes.

---

## 1. Policies

A policy is the rule set. It carries a `category`, a `severity`, the
`applicableResourceTypes` it governs, and a `stages` array (each stage holds the
gates a resource must clear). `create` returns the policy (its id is `data._id`).

```bash
# List (optional filters: category, severity, isActive, search)
curl -s "${auth[@]}" "$BASE/governance/policies?isActive=true&category=compliance" | jq '.data'

# Create -> the policy; its id is data._id
POLICY=$(curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' -d '{
  "name":"Model card required",
  "description":"Every AI model ships a completed model card before deploy",
  "category":"compliance",
  "severity":"high",
  "applicableResourceTypes":["mlModel","aiGatewayModel"],
  "stages":[],
  "isActive":true,
  "isDraft":false
}' "$BASE/governance/policies" | jq -r '.data._id')

# Get, update, delete
curl -s "${auth[@]}" "$BASE/governance/policies/$POLICY" | jq '.data'
curl -s -X PATCH "${auth[@]}" -H 'Content-Type: application/json' \
  -d '{"isActive":false}' "$BASE/governance/policies/$POLICY" | jq '.data'
curl -s -X DELETE "${auth[@]}" "$BASE/governance/policies/$POLICY"
```

`stages` is an array of stage objects (each containing gates); the shape is what
the policy builder produces. Do not hand-author it blind. `GET` an existing
policy and copy its `stages` shape rather than guessing field names.

A policy's approval gates carry `approvalConfig.modelsMayApprove`: whether a model
(STAN, an agent's key, a connected AI app) may decide the gate. It starts `true`; set
it `false` to keep the decision with people (a model's decide then answers `403`); left out
on create, it is `true`.

`applicableResourceTypes` must be drawn from the platform's fixed list. Fetch it:

```bash
curl -s "${auth[@]}" "$BASE/governance/resource-types" | jq -r '.data[] | "\(.id) selectable=\(.selectable)"'
# app workflow addon workspace volume project mlModel fineTuningJob automlJob
# dataSource agent avatar job codeSession abTest aiGatewayModel
# workflowTool dataForge
# A solution workload names one resource ({"type":"app","id":"<id>"}) only for a
# selectable type; any type can be bound whole with id "*" (every resource of
# the type, including ones created later, for everyone the solution applies to).
```

Org-wide views:

```bash
curl -s "${auth[@]}" "$BASE/governance/metrics" | jq '.data'                 # aggregate counts
curl -s "${auth[@]}" "$BASE/governance/audit?action=gate_approved" | jq '.data'  # admin only
```

| Method + path | Scope | Does |
|---|---|---|
| `GET /governance/policies` | `governance:read` | List policies (`category`, `severity`, `isActive`, `q`), each a summary without its `stages` |
| `POST /governance/policies` | `governance:write` | Create a policy, returns it (`data._id`) |
| `GET /governance/policies/:id` | `governance:read` | Get one policy with its `stages` |
| `PATCH /governance/policies/:id` | `governance:write` | Update a policy |
| `DELETE /governance/policies/:id` | `governance:write` | Delete a policy |
| `GET /governance/resource-types` | `governance:read` | Resource types a policy can target |
| `GET /governance/agent-action-options` | `governance:read` | What an agent action rule can say: one object `{ effects, matches, runKinds, outcomes, conditions, approvers, newRule, agentTools }`. `matches` lists `tools` and `toolOperations`; `agentTools { governed, tools: [{ name, title, effects, operations: [{ name, effects }], agents }] }` is the tools of the agents the policy governs (`governed` true), or of the agents the caller may use when it governs none yet, as each agent reported them at its last start. Optional query `policyId` (leave out for a new policy). STAN tool `get_governance_agent_action_options`; Python `client.governance.agent_action_options(policy_id=...)` (returns `matches`, `agent_tools`); JS `getGovernanceAgentActionOptions({ policyId })` |
| `GET /governance/policy-templates` | `governance:read` | Policy templates offered, never attached: `approve-every-call`, `approve-every-change`, `approve-undeclared-tools`, `review-sends-outside-the-organization`, `approve-spends-above-an-amount`, `approve-actions-after-outside-content`, `confirm-deletes-and-sends-in-chat` (a plain list in `data` of `{ id, name, description, policy }`, no paging; STAN tool `list_governance_policy_templates`) |
| `GET /governance/metrics` | `governance:read` | Aggregate governance metrics |
| `GET /governance/audit` | `governance:read` (admin) | Governance audit log (admin only; filters `entityType`, `action`, `userId`, `startDate`, `endDate`) |

### 1.1 Agent action rules

A policy's `actionRules` govern the tool calls of the agents in its solutions (a
solution's `agent` workloads: one agent by id, or `"*"` for every agent). An agent with
no such rule has no check on its calls (its library rules still apply), including when
the check cannot be reached; there are no built-in rules. Only published policies
(active, not draft) apply. A rule is only what the user sets:

| Field | Values |
|---|---|
| `id`, `name` | the rule's id (unique in the policy) and the name every ask and refusal shows |
| `match.effects` | any of `delete`, `destructive` (deletes, overwrites or ends), `send`, `spend`, `write` (every tool not declared read-only), `read` (the tool declares it only reads), `undeclared` (the tool, or a node of the workflow it runs, does not declare what it does), `any` (every call); always as the tool declares them, never guessed from a name |
| `match.tools` | tool names: every call of these tools |
| `match.toolOperations` | `[{ tool, operations: [names] }]`: only some operations of a tool, such as Slack's `delete_message`. A call whose operation the tool does not declare matches too. A rule matches at least one effect, tool or operation |
| `match.runKinds` | `chat` (web chat, iPhone app), `api` (REST / SDK), `visitor` (website visitors), `autonomous` (heartbeats, tasks, workflow triggers, other agents, inbound channels); none = all |
| `match.recipientOutsideOrganization` | `true`: only a send to someone who is not a user of the agent's organization (or to undeclared recipients) |
| `match.amountAbove` | `{ value, unit }`: only a spend above it (or of an undeclared amount, or another unit) |
| `match.afterOutsideContent` | `true`: only once the conversation holds outside content (a result of a connector, an MCP server, a workflow, the web, a computer or code the agent ran, or a message a visitor, a workflow or another agent wrote); the owner's knowledge bases, memories, tasks and artifacts do not count |
| `onMatch` | `require-approval` or `refuse` (never runs) |
| `approvers` | `runPerson` (the chat's person; the agent's owner for autonomous and visitor runs) or `reviewers` |
| `reviewers` | `{ entries: [{type: user\|role\|group, identifier, isActive, canDelegate}], approvalLogic: all\|any\|majority }`, required when reviewers approve or an outcome is `reviewers` |
| `whenApproverUnavailable` | the approver cannot answer now (no stream, the person left, an autonomous or API run): `refuse`, `proceed`, `wait` (held, in the Agent Inbox) or `reviewers` |
| `whenCheckUnavailable` | the governance check cannot be reached: same four outcomes |
| `modelsMayApprove` | `true` / `false`: whether STAN, an agent or a connected AI app may answer the hold (new rules start `true`) |

In the Policy Builder, the action rule card lets the user tick tools and operations from
those the governed agents really have (from `agentTools`, with effect badges), plus a typed
field for other tool names. With no rule there is no hold: there is never a default rule,
gate or hold, and a template is only offered, never attached.

A held call's kind is `delete`, `send`, `spend`, `write` or `read`; the pending
confirmation carries `operation`. The Agent Inbox card, emails, the chat confirm box and
the agent's "Governed by" panel name the operation and its real effect, e.g. "Delete
message with Slack".

Several matching rules each add a requirement of one hold; any `refuse` refuses, any
decline declines. Holds, votes, refusals and outage outcomes are in the governance audit
(`entityType` `agent-action`).

```bash
# Start from the template ("Confirm deletes and sends in chat"), change it, publish it
TEMPLATE=$(curl -s "${auth[@]}" "$BASE/governance/policy-templates" | jq '.data[] | select(.id=="confirm-deletes-and-sends-in-chat") | .policy')
POLICY=$(echo "$TEMPLATE" | jq '. + {isActive:true,isDraft:false}' | curl -s -X POST "${auth[@]}" \
  -H 'Content-Type: application/json' -d @- "$BASE/governance/policies" | jq -r '.data._id')

# Or a rule of your own: sends to outside addresses go to a reviewer, models may not approve
curl -s -X PATCH "${auth[@]}" -H 'Content-Type: application/json' -d '{"actionRules":[{
  "id":"outside-sends","name":"Sends outside the organization",
  "match":{"effects":["send"],"tools":[],"runKinds":["chat","api","visitor","autonomous"],"recipientOutsideOrganization":true},
  "onMatch":"require-approval","approvers":"reviewers",
  "reviewers":{"entries":[{"type":"user","identifier":"<userId>","isActive":true,"canDelegate":false}],"approvalLogic":"any"},
  "whenApproverUnavailable":"reviewers","whenCheckUnavailable":"wait","modelsMayApprove":false}]}' \
  "$BASE/governance/policies/$POLICY" | jq '.data.actionRules'

# Then add the policy to a solution whose workloads include the agents ({"type":"agent","id":"<agentId>"} or "*")
```

A rule with `api` run kind holds runs of apps that send messages over the API: add it only
when the app answers holds (`POST /agents/:agentId/runs/:id/approve|reject`).

---

## 2. Solutions and gates

A **solution** is a resource under governance. Create it, ask what it needs, then
submit each gate, get it reviewed, and check whether it may deploy. `create`
returns the solution (its id is `data._id`).

A marketplace offering is not a resource type of its own: it deploys as the
workloads it creates (app, add-ons, workflows, agent, models, volumes, avatars),
each checked by its own id as when the user creates it. A block holds the
deployment (`governance-hold`, see marketplace.md) until the solution's gates
are complete; it then continues on its own.

```bash
# Create -> the solution; its id is data._id
SOL=$(curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' \
  -d '{"name":"Fraud model v2","description":"Q3 fraud scoring model","workloads":[{"type":"app","id":"'"$APP_ID"'"}],"policyIds":["'"$POLICY"'"]}' \
  "$BASE/governance/solutions" | jq -r '.data._id')

# What must this solution clear? (policies + gates that apply)
curl -s "${auth[@]}" "$BASE/governance/solutions/$SOL/requirements" | jq '.data'

# Submit one gate. gateId is in the path; body names the owning policy + payload.
# data by kind: input {"textValue"} | {"numberValue"} | {"dateValue"} | {"selectedOptions":[...]};
# acknowledgment {"acknowledged":true}; approval {} (asks the reviewers);
# threshold {"metricValue":0.93}; guardrail {"guardrailsVerified":true}.
# Evidence gates take files: POST .../gates/$GATE_ID/evidence with
# -F policyId=$POLICY BEFORE -F file=@report.pdf (a field after the file is refused).
curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' \
  -d '{"policyId":"'"$POLICY"'","data":{"textValue":"Reviewed by the risk team"}}' \
  "$BASE/governance/solutions/$SOL/gates/$GATE_ID/submit" | jq '.data'

# Recompute the solution's overall status after submissions change
curl -s -X POST "${auth[@]}" "$BASE/governance/solutions/$SOL/recompute" | jq '.data'
```

Review side (the approver):

```bash
# Gates awaiting YOUR approval
curl -s "${auth[@]}" "$BASE/governance/reviews/pending" | jq '.data'

# Decide a submission: decision is approved | denied | conditional
curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' \
  -d '{"decision":"approved","comments":"LGTM"}' \
  "$BASE/governance/reviews/$SUB_ID/approve" | jq '.data'
```

An archived user reviews nothing and requests nothing. Archiving a user withdraws
their pending approval requests (the submission carries `withdrawn`
`{reason: "submitter-archived", userId, at}`: in no reviewer's `reviews/pending`,
deciding it answers `invalid-state`, and approval can be requested again), and a
`user` reviewer entry naming them stops counting: each pending request they could
review is decided again by the reviewers left (satisfied when they have all
approved), or, when none is left, escalated to an administrator (an `escalation`
notification; an administrator's decision settles any gate). Decisions they made stand.
Unarchiving them restores their withdrawn requests and their reviews. Their
solutions and policies go with their other resources (transferred or deleted).

Governance notifications always appear in the app (no setting turns them off). Email is
one switch per user: `GET /me` `governanceEmail`, set with `PATCH /me {"governanceEmail":
false}` (Profile > Preferences in the UI), on until turned off. An escalation reaches every
active admin in the app and by email only those whose switch is on.

Enforcement turns governance state into a deploy decision. Both query params are
required:

```bash
curl -s "${auth[@]}" \
  "$BASE/governance/enforcement/check?resourceType=mlModel&resourceId=$RES_ID" | jq '.data'
```

| Method + path | Scope | Does |
|---|---|---|
| `GET /governance/solutions` | `governance:read` | List solutions (`status`, `q`) |
| `POST /governance/solutions` | `governance:write` | Create a solution, returns it (`data._id`) |
| `GET /governance/solutions/:id` | `governance:read` | Get one solution |
| `PATCH /governance/solutions/:id` | `governance:write` | Update a solution (`name`, `description`) |
| `DELETE /governance/solutions/:id` | `governance:write` | Delete a solution |
| `GET /governance/solutions/:id/requirements` | `governance:read` | Policies + gates that apply to it |
| `POST /governance/solutions/:solutionId/gates/:id/submit` | `governance:write` | Submit gate data (body: `policyId`, `data`) |
| `POST /governance/solutions/:id/recompute` | `governance:write` | Recompute the solution's status |
| `GET /governance/reviews/pending` | `governance:read` | Gates awaiting the caller's approval |
| `POST /governance/reviews/:id/approve` | `governance:write` | Approve, deny, or conditionally approve (body: `decision`, `comments`) |
| `GET /governance/enforcement/check` | `governance:read` | Can a resource deploy? (query: `resourceType`, `resourceId`) |

---

## 3. Evidence

Evidence files are the proof attached to a solution's gate submissions. This
endpoint streams one file's bytes by id. Access is checked against the owning
solution first, so the caller must be able to read that solution. The response is
binary with a `Content-Disposition: attachment` filename, so write it to disk:

```bash
curl -s "${auth[@]}" "$BASE/governance/evidence/$FILE_ID" -o evidence.pdf
```

| Method + path | Scope | Does |
|---|---|---|
| `GET /governance/evidence/:id` | `governance:read` | Stream an evidence file blob (attachment) |

---

## 4. Guardrails (AI Gateway)

Guardrails are content rules enforced on a gateway model's inputs and outputs.
They live on the model, so the full picture (how they run during a call, provider
keys, inference) is in `references/ai-gateway.md`. This section is the config
surface only.

A model's guardrails are `enabled` plus `rules`: each rule is `{id, template, name,
enabled, priority, config}`, its `template` one of `GET /ai-gateway/guardrails/templates`.
`PUT` replaces them all, so send the full desired state; an empty `rules` clears them.
Build `RULES` (a JSON array) as `references/ai-gateway.md` shows.

```bash
# Which models can be protected, and are guardrails on?
curl -s "${auth[@]}" "$BASE/ai-gateway/guardrails" | jq '.data'

# Built-in rule templates (a rule's `template`)
curl -s "${auth[@]}" "$BASE/ai-gateway/guardrails/templates" | jq -r '.data[].id'

# Replace a model's guardrails: the full desired state, enabled and rules both required.
# Each rule is {id, template, name, enabled, priority, config}; template ids come from
# GET /ai-gateway/guardrails/templates (see references/ai-gateway.md for the rule config).
curl -s -X PUT "${auth[@]}" -H 'Content-Type: application/json' \
  -d '{"enabled":true,"rules":'"$RULES"'}' \
  "$BASE/ai-gateway/models/$MODEL_ID/guardrails" | jq '.data'

# Dry-run rules on sample text before enabling (direction: input | output)
curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' \
  -d '{"input":"sample text","direction":"input","rules":'"$RULES"'}' \
  "$BASE/ai-gateway/models/$MODEL_ID/guardrails/test" | jq '.data'

# Turn enforcement on/off without touching the rules
curl -s -X PATCH "${auth[@]}" -H 'Content-Type: application/json' \
  -d '{"enabled":true}' "$BASE/ai-gateway/models/$MODEL_ID/guardrails" | jq '.data'

# What fired, and aggregate stats
curl -s "${auth[@]}" "$BASE/ai-gateway/models/$MODEL_ID/guardrail-logs?limit=50" | jq '.data'
curl -s "${auth[@]}" "$BASE/ai-gateway/guardrails/statistics" | jq '.data'
```

| Method + path | Scope | Does |
|---|---|---|
| `GET /ai-gateway/guardrails` | `guardrails:read` | Models with guardrail on/off status |
| `GET /ai-gateway/models/:id/guardrails` | `guardrails:read` | A model's guardrails (`enabled`, `rules`) |
| `PUT /ai-gateway/models/:id/guardrails` | `guardrails:write` | Replace them (`enabled` and `rules`, both required) |
| `PATCH /ai-gateway/models/:id/guardrails` | `guardrails:write` | Turn enforcement on or off (`enabled`) |
| `POST /ai-gateway/models/:id/guardrails/test` | `guardrails:write` | Dry-run rules on text (`input`, `direction`, `rules`) |
| `GET /ai-gateway/guardrails/templates` | `guardrails:read` | Built-in rule templates |
| `GET /ai-gateway/models/:id/guardrail-logs` | `guardrails:read` | What the model's guardrails blocked or changed (`q`, `sort` one of `timestamp`, `direction`, `outcome`, `userId`, `requestId`; `limit`, `cursor`) |
| `GET /ai-gateway/guardrails/statistics` | `guardrails:read` | Aggregate guardrail statistics |

---

## Checklist
- [ ] Policy `stages` copied from an existing policy's shape, not hand-guessed.
- [ ] Agent action rules: each names at least one effect or tool; reviewers named when an approver or outcome is `reviewers`; the policy published and added to a solution with the agents. No policy = no checks.
- [ ] `applicableResourceTypes` values drawn from `GET /governance/resource-types`.
- [ ] Solution flow in order: create, read `requirements`, `submit` each gate, review, `recompute`.
- [ ] `decision` is one of `approved`, `denied`, `conditional`.
- [ ] Deploy gating read from `GET /governance/enforcement/check` (both `resourceType` and `resourceId`), not assumed.
- [ ] Evidence streamed to a file; caller has read access to the owning solution.
- [ ] Guardrail `PUT` sends the full desired state (`enabled`, `rules`); rule templates come from `GET /ai-gateway/guardrails/templates`; dry-run with `POST /ai-gateway/models/:id/guardrails/test` before turning them on. See `references/ai-gateway.md` for enforcement at inference.
