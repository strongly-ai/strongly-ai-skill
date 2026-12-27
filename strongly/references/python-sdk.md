# Python SDK (`strongly`)

The **`strongly` Python SDK** is a convenience wrapper over the same `/api/v1`
REST API the rest of this skill describes. Every SDK call maps to a REST
endpoint, so the per-feature REST references (`references/ai-gateway.md`,
`references/workflows.md`, `references/mlops.md`, `references/model-registry.md`,
`references/apps.md`, `references/agents.md`) stay the source of truth for
fields, bodies, and behavior. This file shows the **Python surface** and points
you to the matching reference for detail.

**When to use it.** Prefer the SDK when you are writing **Python** and the code
runs where Python runs: inside a Strongly **workspace** (Jupyter, Claude Code,
Codex), a training or ETL **script**, a notebook, or a job. For anything else
(shell, another language, a quick one-off call) use raw REST from `SKILL.md`. A
JavaScript/TypeScript SDK also exists (`strongly-js`); this
reference covers Python only.

> Only methods verified to exist in the shipped package appear below. When you
> need a capability not shown here, discover it with a `list`/`retrieve` call or
> drop to the REST reference. Do not guess a method name.

---

## 1. Install and client init (the two-context model)

```bash
pip install strongly             # Python 3.11+
```

The SDK is pre-installed in every Strongly workspace. Init follows the same
two-context rule as `SKILL.md`: **where the code runs** decides how it authenticates.

**Inside Strongly** (a workspace or a deployed app). The platform base URL
(`STRONGLY_API_URL`) is already in the environment and there is no key: the
platform signs every call in as the owner. The client takes **no arguments**:

```python
from strongly import Strongly

client = Strongly()   # STRONGLY_API_URL from the env; no key needed inside Strongly
```

**Outside Strongly** (laptop, CI, any external host). Pass the API key; the
client talks to Strongly Cloud, `https://cloud.strongly.ai`, unless `base_url`
names another install (the SDK appends `/api/v1` itself). Create the key in the
UI under **Settings > API Keys** (a.k.a. Profile > Security > REST API Keys):

```python
client = Strongly(api_key="sk-...")         # Strongly Cloud; or set STRONGLY_API_KEY in the env
client = Strongly(
    api_key="sk-...",
    base_url="https://strongly.example.com",  # another install, such as the company's own; no /api/v1
)
```

Resolution order for credentials: explicit argument, then `STRONGLY_API_KEY` env
var, then (inside a Strongly workspace) none needed. The install comes from
`base_url`, then the `STRONGLY_API_URL` env var, then Strongly Cloud
(`https://cloud.strongly.ai`). Ask the user which install they use when it is
not clear; never guess another host.

**Async.** Every operation has an async twin on `AsyncStrongly`, usable as a
context manager:

```python
import asyncio
from strongly import AsyncStrongly

async def main():
    async with AsyncStrongly() as client:
        resp = await client.ai.inference.chat_completion(
            model="gpt-6-luna",
            messages=[{"role": "user", "content": "Hello!"}],
        )
        print(resp.content)

asyncio.run(main())
```

**Client options.**

| Option | Default | Purpose |
|---|---|---|
| `api_key` | `STRONGLY_API_KEY` env | API key. |
| `base_url` | `STRONGLY_API_URL` env, else `https://cloud.strongly.ai` | The install; SDK appends `/api/v1`. |
| `timeout` | 30 | Request timeout (seconds). |
| `max_retries` | 3 | Automatic retries on transient errors. |

---

## 2. Results, lists, and errors

- **Typed objects.** Methods return typed models with attribute access
  (`app.status`, `resp.content`); the `{ success, data }` envelope is unwrapped
  for you.
- **Auto-paginating lists.** `list()` returns an iterator that fetches more
  pages as you consume it. Helpers: `.to_list()` (all items), `.first()` (first
  match). Pass `status=`, `limit=`, `search=` filters where supported.

```python
for app in client.apps.list(status="running"):
    print(app.name)

first_active = client.workflows.list(status="active").first()
```

- **Typed exceptions.** Failures raise subclasses of `StronglyError`:

```python
from strongly import Strongly, NotFoundError, RateLimitError, ValidationError

try:
    app = client.apps.retrieve("nonexistent")
except NotFoundError as e:
    print(e.message)
except RateLimitError as e:
    print(f"retry in {e.retry_after}s")
```

Others include `AuthenticationError`, `PermissionDeniedError` (map to a missing
API-key scope), `ConflictError`, `InternalServerError`, and `CertificateUnverifiedError`
(a `ValidationError`, 400 `certificate-unverified`: a data source's server certificate could
not be verified; put the CA that signed it in the data source's `sslCa`).

- **Idempotency.** Every POST carries an `Idempotency-Key` (a fresh UUID per call,
  or `idempotency_key=` on `workflows.execute` and `workspaces.execute`); the SDK's
  retries reuse it and wait out a 409 `idempotency-key-in-use`. Pass your own key to
  resend a call safely: the same key and body answers the first result. The same key
  with another body raises `UnprocessableEntityError` (`idempotency-key-reused`).

---

## 3. AI Gateway and model inference

Full detail: `references/ai-gateway.md`. The SDK exposes the gateway under
`client.ai`.

```python
# Chat completion (client.ai.inference)
resp = client.ai.inference.chat_completion(
    model="gpt-6-luna",
    messages=[
        {"role": "system", "content": "You are a helpful assistant."},
        {"role": "user", "content": "Explain transformers in 3 sentences."},
    ],
    temperature=0.7,
    max_tokens=500,
)
print(resp.content)                       # or resp.choices[0].message.content

# Streaming: stream=True yields StreamChunk objects
for chunk in client.ai.inference.chat_completion(
    model="gpt-6-luna",
    messages=[{"role": "user", "content": "Write a haiku about Python"}],
    stream=True,
):
    print(chunk.content, end="", flush=True)

# Embeddings
emb = client.ai.inference.embedding(
    model="text-embedding-ada-002",
    input=["Hello world", "Machine learning"],
)

# Decision model: one-pass typed answers with probabilities, no text
# (a modelType "decision" model; see references/ai-gateway.md "Decision models")
dec = client.decisions.create(
    model=decision_model_id,
    state={"subject": "Cannot sign in", "body": "Our whole team is blocked."},
    questions={
        "team": {"type": "choice", "instructions": "Which team should handle this?",
                 "criteria": {"billing": "Invoices", "access": "Sign-in and accounts"}},
        "blocking": {"type": "noul", "instructions": "Is the customer unable to work?"},
    },
)
print(dec.answers)   # a "refusal" answer means not answered, never "no"
```

Related namespaces: `client.ai.models` (catalog of available models),
`client.ai.provider_keys` (bring-your-own provider keys), `client.ai.analytics`
(usage). The `model` you pass is a model id from `client.ai.models.list()`; do
not assume one exists, list first.

A response's usage model carries the vendor's real token counts, streamed or not:
`prompt_tokens`, `completion_tokens`, `total_tokens` and, each only when the vendor
reported it, `prompt_tokens_details` (its `cached_tokens`: input tokens read from the
vendor's prompt cache, a part of `prompt_tokens`) and `cache_creation_input_tokens`
(input tokens written to it).

---

## 4. Workflows: batch and streaming

Full detail: `references/workflows.md`. Runs are **async**, so poll the execution
(rule 3 in `SKILL.md`).

**Batch.** Build, run, then track the execution:

```python
wf = client.workflows.create(name="Daily ETL", description="Extract, transform, load")

result = client.workflows.execute(wf.id, trigger_inputs={"date": "2026-09-15"})
exec_id = result["execution_id"]

progress = client.executions.progress(exec_id)
print(f"{progress.completed_nodes}/{progress.total_nodes} nodes done")

for span in client.executions.spans(exec_id):
    print(f"  {span.node_id}: {span.status} ({span.duration_ms}ms)")
```

`client.workflows.execute(...)` starts a draft run. Runs are for drafts: on a
**deployed** workflow it is refused (`ConflictError`, 409) unless it names its
`trigger_type` (an app's own trigger). A deployed workflow is invoked at its trigger
(the `invocation.url` in `client.workflows.status(id)`), or by a platform event with
`client.workflows.emit_event(...)`; to test a change, undeploy, run, deploy again.
Traces live under `client.executions` (`retrieve`, `spans`, `logs`, `progress`).

A batch workflow's own environment variables (read by its custom nodes and code
node with `os.environ`) are patched name by name, on a deployed workflow too (its
worker rolls with them):

```python
client.workflows.update(wf.id, environment_variables={"REGION": "eu-west", "OLD": None})
```

**Streaming** (voice and real-time conversation workflows; see also the
Streaming Workflows guide). Sessions are long-lived, so you deploy once then open
sessions against the deployment:

```python
# No idle end or session length cap unless you set one
# (idle_timeout_seconds, max_session_duration_seconds).
client.streaming.deploy(workflow_id="wf-voice-agent")
# With no length cap the session's ws_token is short-lived: keep it fresh
# while the session is live with
# client.streaming.refresh_session_token(session_id, ws_token).

session = client.streaming.start_session(
    workflow_id="wf-voice-agent",
    metadata={"customer_name": "Jane Doe", "language": "en-US"},
)

client.streaming.inject_message(session.session_id,
                                "Order located, shipped April 2.", role="system")

turns = client.streaming.transcript(session.session_id)
client.streaming.end_session(session.session_id)
```

Also on `client.streaming`: `list_workflows`, `list_deployments`, `undeploy`,
`session`, `list_sessions`, `metrics`, `errors`, `handoffs`.

---

## 5. MLOps: experiments, AutoML, fine-tuning

Full detail: `references/mlops.md`.

**Experiment tracking.** The `client.experiments` resource plus top-level
convenience helpers that are most natural inside a training script or workspace:

```python
import strongly

strongly.set_experiment("churn-model")
with strongly.start_run(run_name="rf-baseline"):
    strongly.log_params({"n_estimators": 100, "max_depth": 10})
    strongly.log_metrics({"accuracy": 0.94, "f1": 0.91})
    strongly.log_model(model, "classifier")
```

An exception leaving the `with` block ends the run `failed` and records why
(`error`: the exception's `type`, `message` and `traceback`), shown with the
run's status in the Experiments UI; `strongly.end_run("failed", error=exc)`
records one you caught. `client.experiments.retrieve(run_id).error` reads it.

`log_model` records the model's task (`problem_type` in `MLmodel.json`): a
scikit-learn, XGBoost or LightGBM classifier is `classification`, a regressor
`regression`; pass `problem_type="classification"` for a model it cannot tell
(a PyTorch module). Registering the run's model (`run.register_model(name)`)
makes it the model's `training.problemType`, which drift needs. Set it on a
model registered without one with
`client.model_registry.update(model_id, problem_type="regression")`.

**AutoML.** Train a model from a project dataset:

```python
job = client.automl.create_job(
    name="support-classifier",
    dataset="vol-abc123",          # shared volume id, s3:// path, or URL (a CSV file)
    target_column="label",
    hardware={"cpu_count": 4, "memory_gb": 16, "disk_gb": 50},
    output_volume_name="support-models",
    problem_type="tabular",        # tabular | multimodal | timeseries
    splits={"validation": 0.15, "test": 0.15},
    group_column="ticket_id",      # rows of one ticket stay in one split
    time_limit=600,
    metric="accuracy",
)
```

**Fine-tuning.** Fine-tune, monitor, deploy:

```python
job = client.fine_tuning.create_job(name="support-tone", base_model="meta-llama/Llama-3.2-1B-Instruct",
                                     training_dataset="training.jsonl", volume_id=volume_id,
                                     output_volume_id=output_volume_id, gpu_type="nvidia-a10g", epochs=3)
job = client.fine_tuning.retrieve_job(job.id)   # poll job.status
client.fine_tuning.deploy_model(job.id, deployment_name="support-tone")
```

To classify documents or find entities in them, add `task="document-classification"` or
`"entity-extraction"` and `text_task={"text_column": ..., "label_column": ...}` (or
`"entities_column"`); `deploy_model` then returns a registered model
(`references/mlops.md`, Text models).

Related: `client.drift_detection` (the platform side is `references/drift.md`
and `references/model-evaluation.md`) and `client.feature_store`
(`references/mlops.md`).

---

## 6. Model registry

Full detail: `references/model-registry.md`. Register a version, then deploy it
to a managed endpoint (poll status after deploy):

```python
model = client.model_registry.create(
    name="churn-predictor",
    framework="sklearn",
    problem_type="classification",   # set this if you plan to run drift detection
    description="Production churn model",
)
client.model_registry.deploy(model.id, resources={"cpu": "2", "memory": "4Gi"})
```

A model's `retrain_reason` is why it must be retrained before it can be deployed or started (an
AutoML model that records no trainer image), `None` when it can be; `deploy` and `start` raise
`ConflictError` with it.

---

## 7. Resource management

Full detail: `references/apps.md`, `references/addons.md`,
`references/datasources.md`. Deploys and starts are async, so poll status.

```python
# Apps
app = client.apps.create(name="my-service", image="python:3.11", port=8000)
client.apps.deploy(app.id)
status = client.apps.status(app.id)          # poll until status.rollout.status is "complete" or "failed"
# failed: status.rollout.reason says why, status.rollout.rolled_back_to the version still serving
page = client.apps.logs(app.id, limit=100)   # newest 100 lines; cursor=page.next_cursor reads older
for event in client.apps.follow_logs(app.id, lines=0):   # live; reconnects itself (also agents, executions)
    print(event.pod, event.message)
# A large bundle or file over a connection that may drop: resumable, each part checked by
# SHA-256 and retried; pass upload_id (from on_progress) to go on after a restart.
client.apps.deploy_upload_resumable(app.id, "bundle.zip", deploy_when_built=True)
client.volumes.upload_file_resumable(vol_id, "big.parquet", "datasets/big.parquet",
                                     on_progress=lambda p: print(p.bytes_sent, p.total_bytes))
# A CSV or Parquet data file read as a table, a page of rows at a time (columns, total, rows, next_cursor)
table = client.volumes.read_data_table(vol_id, "datasets/big.parquet", limit=100)
# A STAN artifact (every file attached to a STAN message is one) saved into a volume (bytes never pass
# through the model); a CSV, XLSX or Parquet artifact read as a table first, a page at a time
table = client.stan.read_artifact_table(artifact_id, sheet="Q2", limit=100)
client.volumes.save_artifact(vol_id, artifact_id, path="datasets/upload.csv")

# Addons (managed Postgres/Redis/Mongo/...)
addon = client.addons.create(label="my-postgres", type="postgresql",
                             cpu="500m", memory="1Gi", disk="10Gi")
client.addons.start(addon.id)
creds = client.addons.credentials(addon.id)  # host, port, database
ca = client.addons.ca_certificate(addon.id).ca_certificate  # TLS add-on's CA PEM, a data source's sslCa

# Data sources (connect external stores)
ds = client.datasources.create(name="prod-warehouse", label="Prod warehouse", type="postgres",
                               credentials={"host": "db.example.com", "port": 5432, "database": "app",
                                            "username": "reader", "password": pw, "ssl": True,
                                            "sslCa": ca_pem})  # sslCa: only for a private CA
client.datasources.test_connection(ds.id)
schema = client.datasources.metadata(ds.id)

# Projects and workspaces
project = client.projects.create(name="Churn Model")
ws = client.workspaces.create(name="training-env", environment_type="jupyter",
                              project_id=project.id)
client.workspaces.start(ws.id)
# Once it is running: a command of any length, its whole output. It runs in the
# workspace whatever happens to the connection; a dropped start is resent with the
# same Idempotency-Key, so it never runs twice. start_execution + wait_for_execution
# split the two.
result = client.workspaces.execute(ws.id, "python train.py", cwd="/volumes/local/churn-model/code")
print(result.exit_code, result.stdout)
# Cancel a running one: the command and every process it started are killed
# (status "cancelled", exit_code 137).
started = client.workspaces.start_execution(ws.id, "python serve.py")
client.workspaces.cancel_execution(ws.id, started.id)
```

Also available: `client.volumes`, `client.finops` (`.costs`, `.budgets`),
`client.users`, `client.organizations`.

---

## 8. Agents

Full detail: `references/agents.md`. Promote a workflow into an agent, start it,
then chat (the response streams as SSE event dicts):

```python
client.agents.promote("wf_abc123")           # workflow -> agent mode
client.agents.start("wf_abc123")             # provision the pod
status = client.agents.status("wf_abc123")   # poll until running

for event in client.agents.chat("wf_abc123", "thread_123", "Find last week's meetings"):
    if event.get("event") == "thread.message.delta":
        print(event["data"]["delta"].get("content", ""), end="")
    elif event.get("event") == "thread.run.completed":
        print("\n--- done ---")
```

`client.agents.wake(id)` has an on-demand agent that is asleep ready before its user writes
(it returns at once with its `state`).

An agent asks before an action only when a governance policy's action rules say so
(`client.governance.create_policy(..., action_rules=[...])`; a ready policy from
`client.governance.policy_templates()`, offered never attached: `approve-every-call`,
`approve-every-change`, `approve-undeclared-tools`, `review-sends-outside-the-organization`,
`approve-spends-above-an-amount`, `approve-actions-after-outside-content`, `confirm-deletes-and-sends-in-chat`). Rule effects are
`delete`, `destructive`, `send`, `spend`, `write`, `read`, `undeclared`, `any`; a rule can
also hold only some operations of a tool (`toolOperations`).
`client.governance.agent_action_options(policy_id=...)` returns the choices, with `matches`
and `agent_tools` (the tools and operations the governed agents reported, with effects).
`client.agents.get_tool_report(agent_id)` returns an `AgentToolReport` whose `tools` (each a
`ReportedTool`: `name`, `title`, `effects`, `operations`) say what each tool declares. With
`interactive=True` a call a rule holds for the run's person waits in the stream
(`thread.run.confirmation_required`, with `kind` (`delete`, `send`, `spend`, `write` or
`read`), `operation`, `policy` and `requirements`); answer with
`client.agents.approve_run(agent_id, run_id, tool_call_id, reason=None)`,
`client.agents.reject_run(agent_id, run_id, tool_call_id, reason=None)` (the call is not run,
the agent is told it was declined, and the conversation goes on) or
`client.agents.cancel_run(agent_id, run_id)`. Approve and reject answer an `AgentRunOutcome`
(`approved`, `decided`, `votes`): `decided` is `False` (and `approved` `None`) while other
approvers (reviewers) are still to answer. On a run that ended its turn on the held call (`awaiting_confirmation`: nobody
answered in the stream, and the call waits in its approvers' Agent Inboxes) a decided answer
resumes the conversation in a new run, `resumed_run_id`. `ConflictError` when the run is not
waiting on that call; `PermissionDeniedError` when you may decide none of its rules, or you call
as a model and a rule does not allow models. An agent with no such rule never waits.

STAN is not under governance: `client.stan_settings.update_approvals(ask_before={"effects":
["delete"]}, autonomous_deletes="refuse", ...)` sets its own approval rules (effects as
above except `undeclared`, and `access`; no limits until set; read them on `client.stan_settings.personality().approvals`). A STAN run that holds a call
reads `awaiting_approval` with `pending_approval`; answer with `client.stan.approve_run(run_id)`
(the next run runs the stored call first) or `client.stan.reject_run(run_id)`.
An admin reads STAN's own numbers per organization with `client.stan_settings.quality(from_=..., to=...)`
(a `StanQualityOverview`; the last 30 days when no period is given).
`client.agents.update_config(agent_id, inbox_messages=True)` lets the agent send its person
Agent Inbox messages (updates or questions); off by default.
`client.agents.update_config(agent_id, agent_messages_start_runs=True)` makes a direct message
from another agent also start a run on it (off by default); `client.agent_messages.send(...)`
then answers its `run` (`thread_id`, `run_id`, `queued`, `error`).
`client.agents.update_config(agent_id, task_retries=2)` tries a failed fire of the agent's tasks
again up to twice (0 by default); `client.tasks.create(..., retries=2)` sets it for one task
(`update(task_id, clear_retries=True)` follows the agent again); `client.tasks.fires(task_id)`
lists each fire's `tries`.
`client.agents.update_config(agent_id, parallel_helpers=True)` lets the agent have helpers look up
the parts of a hard question at the same time (off by default; applied by `redeploy`).
`client.agents.update_config(agent_id, team_agent_ids=["wf_b", "wf_c"])` lets the agent ask those
agents of the same owner to do parts of its work, several at the same time (none by default; applied
by `redeploy`); `client.agents.list_team(agent_id)` names them.
`client.agents.update_config(agent_id, voice={"enabled": True, "speechToTextModelId": "...",
"textToSpeechModelId": "...", "voice": "..."})` lets people talk with the agent in a call (applies at
once; `voice=False` removes it); `client.agents.config(agent_id).voice_channel` holds the `workflow_id`
for `client.streaming.start_session(...)`.
`client.agents.update_config(agent_id, dreaming=True)`, and for STAN
`client.stan_settings.update_preferences(dreaming=True)`, suggest changes to memories and skills once
a day (off by default). Each waits in the user's Agent Inbox; `client.dream_proposals.list()` reads
them and `client.dream_proposals.revert(proposal_id)` takes an accepted one back.
`client.agents.chat(..., idempotency_key="msg-42")` makes a resent message start no second run:
its stream then yields only `thread.run.existing` (`run_id`, `thread_id`, `status`).

Read what a run did after the fact, with no need to capture its stream (the same methods,
awaited, on the async client's `client.agents`):

```python
runs = client.agents.list_thread_runs("wf_abc123", "thread_123")   # the thread's runs, newest first
run = client.agents.retrieve_run("wf_abc123", run_id)              # one run: status, usage, tool calls in order
run.web_search                                                     # set only when the agent has web search on: its searches are not tool calls
```

A run's usage is the AI Gateway's usage object summed over its model calls
(`references/agents.md` section 5).

Agents answer from knowledge bases (`references/agents.md` section 8):

```python
kb = client.knowledge.create(  # encrypted=True: private to you and the people you share it with
    name="Meeting notes", index_model_id=chat_model_id, embedding_model_id=embedding_model_id
)
client.knowledge.add_document(  # or file=...; metadata is optional, a search filters on it
    kb.id, filename="rooms.md", content="# Rooms\n\n...", metadata={"type": "notes", "year": 2026}
)
client.knowledge.import_artifacts(kb.id, artifact_ids=[artifact_id], metadata={"type": "policy"})
client.knowledge.add_text(  # text you already have, as the sections you write (nothing is parsed)
    kb.id, name="Stand-up 2026-03-01", metadata={"type": "notes"},
    sections=[{"title": "Decisions", "text": "Ship on Friday.", "pages": [1, 1]}],
)
# Replace an add_text document's WHOLE content (same id); the old content is searched until the new is ready.
doc = client.knowledge.replace_text(
    kb.id, document_id, name="Stand-up 2026-03-01", metadata={"type": "notes"},
    sections=[{"title": "Decisions", "text": "Ship on Monday."}],
)
print(doc.replacement.status)  # "pending"; later None (in place) or "failed" (+ .error; old content stays)
# A new file in an add_document document's place (same id; metadata left out = kept).
doc = client.knowledge.replace_document(kb.id, document_id, file="pricing-faq.pdf")
# A PDF whose parts differ: metadata per run of PHYSICAL pages (also on replace_/set_document).
doc = client.knowledge.add_document(
    kb.id, file="report.pdf", metadata={"type": "report"},
    page_metadata=[{"pages": [2, 3], "metadata": {"area": "labs"}},
                   {"pages": [4, 5], "metadata": {"area": "therapy"}}],
)
# Or name the document by YOUR OWN key and keep no document id: set it whole every time.
result = client.knowledge.set_document(  # or filename=/file=/content= for a file
    kb.id, "note:4182", name="Stand-up 2026-03-01", metadata={"type": "notes"},
    sections=[{"title": "Decisions", "text": "Ship on Monday."}],
)
print(result.change, result.document.id)  # "created", "replaced" or "unchanged" (nothing embedded)
doc = client.knowledge.retrieve_document_by_key(kb.id, "note:4182")  # doc.key, doc.content_hash
client.knowledge.remove_document_by_key(kb.id, "note:4182")
print([(d.name, d.status) for d in client.knowledge.retrieve(kb.id).documents])  # wait for "ready"
client.knowledge.update_agent_knowledge_bases(agent_id, knowledge_base_ids=[kb.id])  # then restart
client.knowledge.add_member(kb.id, user_id=user_id, role="user")  # search and read; "editor" also changes documents
client.knowledge.set_visibility(kb.id, "public")  # or "private"; refused for an encrypted one
# What the agent finds: EVERY section the filters select, ranked by meaning and keywords
# together, paged as iterated. hit.matched says whether a section matches the query; only a
# matched hit has hit.passage (its own text when short: hit.whole_text True, else the best part).
search = client.knowledge.agent_search(
    agent_id, "where is the planning meeting", filters={"type": ["notes", "policy"]}, limit=10
)
for hit in search:
    if hit.matched:
        print(hit.document_name, hit.title, hit.pages, hit.metadata, hit.passage, hit.whole_text)
print(search.total, search.matched_total)  # sections selected; how many match (0: nothing matches)
print(search.matched_not_shown)  # matches ranked after the last page fetched (>0: more to read)
print([(d.document_name, d.status) for d in search.not_included])  # documents NOT searched
# The same matches ordered by a metadata key instead of best match first (here: newest first).
newest = client.knowledge.agent_search(
    agent_id, "where is the planning meeting", sort={"key": "date", "order": "desc"}
)
# A question about the whole collection: read every section the filters select.
question = "List every decision made"
read = client.knowledge.agent_read(agent_id, question, filters={"year": {"gte": 2026}})
print([(f.document_name, f.pages, f.finding, f.quote) for f in read.findings])
print(read.complete, read.failed, read.rejected, read.not_included)  # what it does not cover
if read.failed or read.rejected:  # read exactly those sections again
    again = client.knowledge.agent_read(
        agent_id, question, filters={"year": {"gte": 2026}}, sections=[*read.failed, *read.rejected]
    )
# One part at a time, to show progress: agent_read_page(..., cursor=part.next_cursor) until None.
```

A search's results are every match only while `search.not_included` is empty (documents still
indexing or failed are not searched). A full read covers everything only when `read.complete`
is true: `failed` sections were not read, `rejected` sections had findings dropped because
their quote was not in the section's own text, and `not_included` documents were not read at
all (status `"could not be opened in time"` is a ready document that did not load: read it
with a new read whose `sections` name its sections); say so in any answer built on it.
`read.progress` (`sections_read`, `sections_total`, `documents_read`, `documents_total`) only
shows how far a read is: `sections_total` can be `None` and a finished read can have read
fewer sections than it, so never compare them to judge a read; use `complete`. A
`ConflictError` (409) while paging a search or a read means the documents changed: start again
from the first page.

`replace_text` (a document added with `add_text`) and `replace_document` (one added with
`add_document`) keep the document's id, and its metadata when `metadata` is left out. A
refused replace is a `ConflictError` whose `error_code` says why: `"not-a-text-document"` /
`"not-a-file-document"` (use the other replace; an artifact's document follows its
artifact), or `"replaced-meanwhile"` (another replacement of the same document was under way;
nothing changed; call again in a moment). Only `"replaced-meanwhile"` is worth sending again,
and the SDK never resends it by itself.

`set_document(kb_id, key, ...)` is the way to keep a knowledge base in step with records you
already have: the key is your own id (1 to 256 letters, digits, `.`, `_`, `:` or `-`, per
knowledge base), so you keep no document id and make no add/replace decision. Every call sends
the WHOLE document (`metadata` left out means none). The first call adds it (`change`
`"created"`), other content replaces it in place (`"replaced"`, same id, only passages whose
text changed are embedded), and the content it already has changes nothing and embeds nothing
(`"unchanged"`), so calling it again is always safe. A key set as text cannot be set to a
file nor the other way: `ConflictError` with `error_code` `"source-type-changed"` (remove it
by key first). `adopt=document_id` on the first call gives the key to an existing document
that has none, so moving to keys makes no second document. Never reuse a key for unrelated
content. Workflows do the same with the Knowledge Document node's `set` and `delete-by-key`
operations.

`page_metadata` (a PDF only, on `add_document`, `replace_document` and `set_document`) gives
runs of the PDF's physical pages (1-based, whole, not overlapping) their own metadata. A
section wholly inside one run carries it as its own; a section crossing a run's edge is split
at the page boundary. It belongs to the file: a replace or set without it has none. Any other
file is refused (`ValidationError`, 400), a text document by the SDK itself (`ValueError`); a
run past the last page fails the
document (`status` `"failed"`, its `error` names the page count).

`client.knowledge.reembed(kb.id).requeued` embeds a knowledge base's documents again with its
current embedding model (owner only; `ConflictError` while a document is still being indexed).
A knowledge base takes only an embedding model that records its context window:
`knowledge.create` and `knowledge.update` raise `ValidationError` (400), naming the model, for
one that has none. A custom-endpoint embedding model states it on
`client.ai.models.create(..., model_type="embedding", context_window=8192)` and changes it with
`client.ai.models.update(model_id, context_window=...)`; a self-hosted one takes its own from
the deployed model.
`client.knowledge.permissions(kb.id).app_grants` lists the people who reach it through an app;
`client.knowledge.remove_app_member(kb.id, app_id, user_id)` ends one (owner only).

Inside an app, a share can cover only part of a knowledge base:
`client.for_user(token).knowledge.add_member(kb.id, user_id=user_id, role="user",
scope={"type": ["lab", "imaging"], "date": {"gte": "2026-01-01"}})`. `scope` is written as
`filters` are and is taken only with role `"user"`: through that app the person finds and reads
only the sections whose metadata matches, and neither they nor an agent acting for them
changes anything. For sections that match one condition or another, pass
`scope={"anyOf": [{"team": "design"}, {"year": 2026}]}`: 1 to 1024 conditions, `anyOf` the only
key, no nesting; a section is inside when it matches at least one of them whole. Sharing again with another scope replaces it; sharing again without one, or
with another role, raises `ConflictError` (409): `remove_member` first, then share the whole
knowledge base. To the owner, each entry of `permissions(kb.id).members` and `.app_grants`
carries the member's `scope` (`None` for the whole knowledge base).

A share made inside an app can end: `add_member(..., expires_at="2026-12-31T23:59:59Z")` (ISO
8601 with its zone, after now). After it the person reaches nothing by it and it is not
listed; sharing again without `expires_at` keeps the end, `clear_expires_at=True` removes it.
`members[].expires_at` and `app_grants[].expires_at` show it. A knowledge base created through
an app is managed by that app's own client (no user token): it manages the documents and the
shares to the app's own users (role `"user"`), and is never given the content.

Filters match a section's metadata by key: a value, a list (any of them), a range
`{"gte": ..., "lte": ...}` or `{"noneOf": [...]}` (none of them); several keys must all match.
`filters={"tags": {"noneOf": ["draft", "internal"]}}` keeps a section whose `tags` (one value,
or a list) equals none of the listed strings, numbers or booleans: at least one value, and
`noneOf` the only key of its object. A section without the key does not match; one whose
value is an empty list does. `filters={"requires": {"subsetOf": ["general", "labs"]}}` keeps a
section whose every `requires` value is one of those listed (zero or more; an empty list value
always matches; `subsetOf` the only key of its object; a section without the key does not
match). A share's `scope` takes both too, in its one condition or in each condition of `anyOf`
(typed `NoneOf` and `SubsetOf`, in `strongly.resources.knowledge`). Use `agent_search` for an
answer that sits in a few places and `agent_read` when the answer needs everything
(`references/agents.md` section 8).

`kb.agent_receipts(agent_id, run_id=None)` pages an agent's read receipts: every section a run
of it was handed by a knowledge read (`KnowledgeReadReceipt`: ids, `tool`, `given`, `pages`,
`metadata`, never text; `metadata` is `None` for an encrypted knowledge base whose key you do
not hold). With `run_id`, one run's in the order handed. For whoever manages the agent, and the
agent's own app on its own client.

---

## Checklist
- [ ] Inside Strongly: `Strongly()` with no args (env supplies URL + key). Outside: pass `api_key` + `base_url` (host, no `/api/v1`).
- [ ] Prefer the SDK from Python (workspace, script, notebook); use raw REST elsewhere.
- [ ] Treat the matching `references/*.md` as the source of truth for fields; the SDK just wraps those endpoints.
- [ ] Poll after every async op: `apps.status`, `executions.progress`, `agents.status`, model/fine-tuning `status`.
- [ ] Iterate `list()` results directly; use `.to_list()` / `.first()` when you need a value.
- [ ] Catch typed exceptions (`NotFoundError`, `RateLimitError`, `PermissionDeniedError`); a permission error usually means a missing API-key scope.
- [ ] Do not call a method not shown here without confirming it exists; discover via `list`/`retrieve` or drop to REST.
