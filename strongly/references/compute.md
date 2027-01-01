# Compute

Strongly **compute** is managed infrastructure a user runs interactively or wires
into their work: **workspaces** (a JupyterLab, VS Code, RStudio or custom IDE),
saved **environments** (a size, and optionally a custom image), attached
**compute clusters** (Ray, Dask, Spark), **node pools** (the machines each kind
of workload runs on), **volumes** (a project's volume: a git code half plus a per-file
versioned data half; a volume created as shared: the data half only), and
**code sessions** (a coding-assistant CLI driven over a workspace terminal).

Read this when the task is: creating or starting a workspace, sizing it from a
saved environment or a custom image, attaching a distributed cluster, finding
what machines a workload may run on, creating or sharing a volume (volumes mount automatically,
there is no attach step), or running
Claude Code / Codex in a workspace through a code session.

A **workspace is where Claude Code, Codex or OpenCode runs and code executes**.
This Strongly skill is installed into each coding assistant chosen for the
workspace at every start, downloaded from GitHub (if it cannot be downloaded the
workspace does not start, and says why), and a workspace can be deployed straight
into a running app: see `references/apps.md` for the app deploy,
proxy, and identity mechanics.

**Auth** follows `SKILL.md`: outside Strongly you send `X-API-Key` to
`$HOST/api/v1`; inside Strongly (workspace or app) the base is
`$STRONGLY_API_URL/api/v1` and the bearer is auto-injected. Below, `$BASE` is
whichever applies, and set the key once (outside Strongly):

```bash
export STRONGLY_API_KEY=sk-...        # Profile -> Security -> API Keys
BASE="$HOST/api/v1"; auth=(-H "X-API-Key: $STRONGLY_API_KEY")
# Inside Strongly (a workspace, app or job): BASE="$STRONGLY_API_URL/api/v1"; auth=()   # signed in as you, no key
```

**Async rule:** creating or starting a workspace or cluster returns
immediately and finishes later. Always poll the matching `status` endpoint until
it reports running or ready before you use the resource. Never report success on
the create call alone.

---

## 1. Workspaces

A workspace is a single IDE: `environmentType` picks the IDE (`jupyter` for
JupyterLab, `vscode` for VS Code server, `rstudio` for RStudio Server, or `custom`
for an IDE your environment's image runs itself, on `customPort`, default 8888).
Sizing is required and is a separate axis: pass a saved `environmentId` (section 2;
`custom` needs one, for its image) or spell out `customResources`
(`{ cpu, memory, disk, gpu?, gpu_type? }`). There is no default size, and a
workspace needs at least 0.5 CPU and 1 GB of memory (the platform's own containers
take their share out of it).

| Method + path | Scope | Purpose |
|---|---|---|
| `GET /workspaces` | `workspaces:read` | List. Filters: `q`, `status`, `projectId`, `limit`, `cursor`, `sort`. |
| `GET /workspaces/stats` | `workspaces:read` | The list's counts with its filters: `{ total, byStatus[{status, total}], byEnvironment[{environment, total}] }` (the IDE), most first, not a page. |
| `POST /workspaces` | `workspaces:write` | Create. Required: `name`, `description`, `environmentType`. |
| `GET /workspaces/:id` | `workspaces:read` | Get one. `syncStatus`: `synced` when all its work is on its volumes, else `unsynced`, `syncing` or `conflict`. `actionState` `{ action, error, failedAt }`: the last start, stop, restart or delete could not be carried out, and why (`status` still says what the workspace is): tell the user the reason. `interrupted` `{ pod, at, message? }`: its machine took it away, and why, until its next start, stop or restart. |
| `PATCH /workspaces/:id` | `workspaces:write` | Update `name`, `description`, its services (`addons`, `dataSources`, `aiGateways`, `mlModels`, `workflows`, `featureStores`, `agents`; each add-on's and data source's Python client is installed at start), `codingAssistants` (at most one), `skillIds` and `assistantModelId` (Cline's model) (from the next start or restart), or `environmentVariables` (before its first start). `workspaceVolumeSize` (e.g. `"40GB"`) grows the persistent `/workspace` disk at any time, in any status (`stopped` and `error` too); it never shrinks: a size not larger than the current one is `400`, and so is any size on a workspace on a compute cluster (it has no fixed disk: its shared storage grows as it is used). While the disk grows the workspace carries `diskGrowth` `{ to, since, waiting }` (absent once it has the size), and another size meanwhile is `409`. A workspace whose disk filled up is recovered by growing it. CPU, memory, GPU, IDE and image are fixed at create. |
| `DELETE /workspaces/:id` | `workspaces:write` | Delete, with its `/workspace` disk and everything not synced. Safe ONLY when `syncStatus` is `synced`: otherwise sync and check the sync saved everything, or say what is not saved and get the user's yes. Gone when `GET` answers `404`; one that could not be deleted stays, with why in `actionState`. |
| `POST /workspaces/:id/start` | `workspaces:write` | Start a stopped workspace. A CPU size larger than every machine its pool may start is refused `400`, naming the largest size that runs in CPU and memory (`GET /compute/pools`), and so are two shared volumes of one name. `409` when it is being deleted, or was stopped or started again meanwhile. |
| `POST /workspaces/:id/stop` | `workspaces:write` | Stop a workspace that is running, starting or in error. |
| `POST /workspaces/:id/restart` | `workspaces:write` | Restart: open notebooks, terminals and processes end; `/workspace`, volumes and unsynced work are kept. Refused as a start is. |
| `GET /workspaces/:id/status` | `workspaces:read` | Live status (poll this until running). |
| `GET /workspaces/:id/metrics` | `workspaces:read` | CPU / memory usage. |
| `GET /workspaces/:id/pod` | `workspaces:read` | Why it is starting, waiting or restarting: `phase`, `restartCount`, `lastTerminated` `reason` (such as `OOMKilled`, out of memory) and `pendingReasons`. `404` when stopped. Read it when a workspace is stuck starting or restarts. |
| `GET /workspaces/:id/time-series` | `workspaces:read` | CPU and memory over time, from hourly records (`window` `24h`, `7d`, `30d`). |
| `GET /workspaces/:id/logs` | `workspaces:read` | Logs. `type` is `pod` (the IDE's own log, the default) or `deploy` (its start-up log). |
| `POST /workspaces/:id/sync` | `workspaces:write` | (Inside a workspace, its own id is `$STRONGLY_WORKSPACE_ID`.) Save to durable storage: commit and push the project volume's code on the branch checked out in the workspace (a shared volume's code is read-only: its result is `skipped: read-only`), and save each changed data file, in every volume the user may write, as a new version. Stop/start/restart keep unsynced work; only delete loses it. Sync to make work durable, visible to others, and buildable (an app builds from synced code) (section 5). Answers `202` at once with the sync (`_id`, `status: running`): it runs in the background, data committed in batches. 409 while another sync of the workspace runs. |
| `GET /workspaces/:workspaceId/syncs/:id` | `workspaces:read` | A sync: `status` `running`, then `completed`, `cancelled` or `failed` (a volume was not saved); per volume `status`, `progress` (`filesTotal`, `bytesTotal`, `filesSaved`, `bytesSaved`) and `result`: `code` (`branch`, the one it was saved on; `notSaved` `[{path, reason}]`; `error`; on a conflict `files` and `sides`), `data` (`saved`, `changed`, `deleted`; `skipped` `[{path, reason}]`; `conflicts`; `refreshError`; `error`), or `error`. `completed` alone does not mean all is saved: the workspace's `syncStatus` does (section 5). Poll until it is no longer `running` before building an app or running a job on the data. |
| `POST /workspaces/:workspaceId/syncs/:id/cancel` | `workspaces:write` | Stop a running sync before its next batch; what it committed stays. |
| `POST /workspaces/:id/execute` | none (owner only) | Run a shell command `{ command, cwd? }` in the running workspace. It runs there until it exits (no time limit), whatever happens to the request. Answers within 20 s: `200` with the execution ended (`exitCode`, `stdout`, `stderr` from the start) or `202` with it `running`. Send `Idempotency-Key: <uuid>` and resend with the SAME key when the connection drops: it answers the same execution and never runs the command twice (422 `idempotency-key-reused` for the same key with another command; 409 `idempotency-key-in-use` with `Retry-After` while the first is still answering; a key is kept 24 h from its first request; a `202` carries `Location`). `409` `workspace-not-ready` while it starts. |
| `GET /workspaces/:workspaceId/executions/:id` | none (owner only) | Follow an execution: `status` (`running`, `completed`, `failed` with `error` when the workspace stopped or restarted, `cancelled`), `exitCode`, and a page (up to 1 MiB each) of `stdout`/`stderr` from `cursor`. Read until `meta.nextCursor` is null, appending each page; sleep ~2 s between reads while it runs. Output is never cut off. |
| `POST /workspaces/:workspaceId/executions/:id/cancel` | none (owner only; a key needs `workspaces:write`) | Cancel a running command: its whole process group (the command and every process it started, `sudo` ones too) is killed; it ends `cancelled`, `exitCode` 137 (`error` names any process that could not be stopped). Answers the execution with its output; an ended one as it is. `409` while it is still starting. An agent's cancelled run cancels its running command the same way. |

Optional wiring on `POST /workspaces` (all optional): `projectId` (the project's
volume mounts at `/volumes/local/<name>/{code,data}`; see `references/projects.md`),
`dataSources`, `addons`, `aiGateways`, `workflows` (arrays of ids),
`environmentVariables` (object: the workspace's own; a name the platform sets in a
workspace, such as `WORKSPACE_ID`, `STRONGLY_SERVICES` or `STRONGLY_API_URL`, or
`STRONGLY_API_KEY` is refused with 400), `codeSessionEnabled` (add a terminal an assistant
can drive), `codingAssistants` (at most one: `claude-code`, `codex` or `opencode`, CLIs
the user signs in to, Jupyter and VS Code; or `cline`, a VS Code extension for `vscode`
workspaces only, which then needs `assistantModelId`, the id of an AI Gateway chat model
the user may use: Cline calls it through the AI Gateway as the user, no key stored) and
`skillIds`, `environmentId`, `customResources`,
`customPort` (for `custom`), `cluster` (section 3), and `useSpot` (spot
capacity: cheaper, can be reclaimed) with `spotFallback` (default true: on-demand
when no spot is available; false waits for spot). Apps (`POST /apps`, `PATCH
/apps/:id`) and jobs (`POST /jobs`, `PATCH /jobs/:id`) take the same two fields;
an environment carries no spot setting.

```bash
# Create a Jupyter workspace, then poll status until it is running.
WS=$(curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' \
  -d '{"name":"ml-lab","description":"training scratch","environmentType":"jupyter",
       "customResources":{"cpu":"2","memory":"8Gi","disk":"20Gi"}}' \
  "$BASE/workspaces" | jq -r '.data._id')

curl -s "${auth[@]}" "$BASE/workspaces/$WS/status" | jq '.data'   # repeat until running
```

---

## 2. Environments

An environment is a saved, named hardware tier (and optionally a prebuilt custom
image) that a workspace sizes from via `environmentId` (the environment's `_id`).
Supplying `baseImage` and/or `dockerfile` triggers an image build: poll
`GET /environments/:id` for `buildStatus: "success"` and `imageName` before
binding it.

| Method + path | Scope | Purpose |
|---|---|---|
| `GET /environments` | `workspaces:read` | List saved environments (cursor-paged). Query `enabledOnly`; `includeUsage` adds `usageCount` and `inUse` to each. |
| `POST /environments` | `workspaces:write` | Create; answers `201` with the environment. Required: `name`. Optional: `description`, `vcpu`, `memoryGb`, `gpuCount`, `gpuType`, `storageGb`, `isPublic`, `baseImage`, `dockerfile`. |
| `GET /environments/base-image-status` | `workspaces:read` | `statuses` by environment id: `current` / `outdated` / `unknown`. |
| `GET /environments/:id` | `workspaces:read` | Get one, including `buildStatus`, `imageName`, `buildLogs`, `versions` and `usageCount`. |
| `PATCH /environments/:id` | `workspaces:write` | Update; answers with the environment. A `baseImage` / `dockerfile` change triggers a rebuild. |
| `DELETE /environments/:id` | `workspaces:write` | Delete (`204`; refused while any app, job, workspace, workflow, or model uses it). |
| `POST /environments/:id/rebuild` | `workspaces:write` | Rebuild as a new immutable version against the current base-image digest. |

```bash
# Pick a saved tier for a workspace, or fall back to customResources if none fits.
curl -s "${auth[@]}" "$BASE/environments?enabledOnly=true" | jq '.data[] | {_id, name, vcpu, memoryGb, gpuCount}'
```

---

## 3. Compute clusters (attached to a workspace)

A distributed-compute cluster (Ray, Dask, or Spark) is not a standalone resource:
you attach one at workspace-create time with the `cluster` object on
`POST /workspaces`. The connect string and dashboard are injected into the
workspace as `STRONGLY_SERVICES.cluster`. The cluster is provisioned when the
workspace deploys, deleted when it stops (no idle cost), and recreated on start.
`POST /workspaces/:id/start` answers at once with a cluster too; poll
`GET /workspaces/:id` until `status` is `running`, which a workspace with a
cluster reaches only once `cluster.status` is `ready` (`provisioning` until
then). A cluster that cannot start (one no machine fits) fails the start:
`status` `error` with the reason in `error`, and `cluster.status` `error` with
the same reason in `cluster.error`.

`cluster` shape:

```json
{
  "engine": "ray",
  "coordinator": { "cpu": "2", "memory": "4Gi" },
  "worker": { "cpu": "2", "memory": "8Gi", "gpu": 0, "gpuType": "nvidia-t4" },
  "workers": 3,
  "autoscale": { "enabled": true, "maxWorkers": 8 }
}
```

`engine` is `ray`, `dask`, or `spark`. `gpu` / `gpuType` on the worker and the
whole `autoscale` block are optional. Omit `cluster` for a workspace with no
cluster.

**GPU workers:** a Ray GPU worker has the GPU driver but no GPU framework. Add the
one the code uses per job with `runtime_env`, packaged with its CUDA libraries,
then request the GPU per task:
`ray.init(connect, runtime_env={"pip": ["cupy-cuda12x[ctk]"]})` (or `["torch"]`) and
`@ray.remote(num_gpus=1)`. Plain `cupy-cuda12x` fails ("libcurand ... No such file").
Dask GPU workers run RAPIDS (dask-cuda, cuDF, CuPy installed); their numpy 2.0.2 vs
the workspace's 2.1.3 shows a harmless version note.

```bash
curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' \
  -d '{"name":"ray-lab","description":"distributed training","environmentType":"jupyter",
       "cluster":{"engine":"ray","coordinator":{"cpu":"2","memory":"4Gi"},
                  "worker":{"cpu":"2","memory":"8Gi"},"workers":3}}' \
  "$BASE/workspaces" | jq '.data'
```

---

## 4. Node pools

GPU types come from the admin Compute selection: `GET /compute/gpu-options`
(`compute:read`, any user; STAN `list_gpu_options`, SDK `client.compute.list_gpu_options()`)
lists `{ gpuType, gpuCount, instanceType }`. Every create, deploy and start that names a
`gpuType` (environments, workspaces, jobs, apps, add-ons, models, fine-tuning, AutoML,
workflows) refuses any other with `400 validation-error` naming the available ones. Read it
before choosing a type; leave `gpuType` out (Auto) where it is optional.

Node pools are the platform workload pools that back the resources above.
`GET /compute/pools` (`compute:read`, any user, a plain array) shows each pool as it is now:
what it may start (`instanceSizes`, `instanceCategories`, `capacityTypes`), `allowedSizes`
(every machine type with `maxCpu`, `maxMemoryGib`, `maxDiskGib` and `maxGpus`: the most one
workload can be given on it) and `capacity` (`nodes`, `spotNodes`, `allocatable`,
what your organization's workloads `requested`, and your workloads `pending` a machine with
the scheduler's reasons). On a multi-tenant install anyone but a platform admin gets no `nodes`,
`spotNodes` or `allocatable`, and the reasons carry no node counts (they move with other
organizations' load). Use it to confirm machines scaled down or why a workload waits. What runs
one resource now: `GET /workspaces/:id/pod`, `/apps/:id/pod`, `/addons/:id/pod`,
`/ai-gateway/models/:id/pod`, `/mlops/models/:id/pod`, `/avatars/:id/pod`,
`/jobs/:jobId/executions/:id/pod`. A
workspace runs in `user-workspaces`, a job run in `user-jobs`, an app in
`user-apps`, an add-on in `user-addons`, an agent in `user-agents`, a workflow in
`user-workflows`, a CPU model in `ai-cpu`; anything with a GPU runs in `ai`.

**Sizes are the whole workload.** The CPU, memory, GPU count and disk set on a workspace,
job, app, add-on, self-hosted model, fine-tuning run or deployed workflow are its WHOLE size.
Strongly's helper services beside the user's code (sign-in proxy, outbound proxy, data
volume mounts, model cache upload, metrics) are taken OUT of that size, never added on top:
set 4 GB and the workload uses 4 GB in total. A size too small to hold the helpers is
refused naming them. A size bigger than the largest allowed machine gives one workload is
refused `400 validation-error` naming the resource and both figures, and nothing is
created, e.g. "A workspace cannot start: 100 GiB disk asked; the largest machine allowed
gives one workload 88 GiB." This holds on every path (UI, REST, STAN, SDK). Before choosing
a large size, read the pool's `allowedSizes` (`instanceType`, `maxCpu`, `maxMemoryGib`,
`maxDiskGib`, `maxGpus`) and stay at or under the largest entry.

---

## 5. Volumes

A project's volume has two halves that mount together. The **code half** is a git
repository; the **data half** is a per-file versioned file store: in a
workspace each file you wrote becomes a new version of that file when you Sync; a
job run or an app saves each written file as a new version on its own; a write
over REST is a new version at once. Reads return the latest or a pinned version.
There is no single whole-volume version, each file carries its own head version.
A volume **created as shared** holds the data half only: it has no `code`. A
project's volume changed to shared, or kept when its project is deleted, keeps
its `code`, read-only outside the project.

**Code is written only by the people who can edit the volume's project.**
Everywhere else (other projects' workspaces and jobs, apps) its `code/` is
mounted read-only, and a write to it (a push, a branch, a file edit) is refused
with 403. To reuse code elsewhere, change the project's volume to shared; others
read it.

A project volume's `code.filesystemType` picks how the code half is backed:
- **`github`**: an external GitHub repo. Pass `repoUrl`, `branch`, and an optional
  `sshKeyId` (an SSH key the user already registered in their profile, listed by
  `GET /me/github-ssh-keys`). Commits and pushes sync to that GitHub repo.
- **`azure-devops`**: the same for an Azure DevOps repo: `repoUrl` is
  `git@ssh.dev.azure.com:v3/organization/project/repository`, the keys are at
  `GET /me/azure-devops-ssh-keys`.
- **`strongly`**: a platform-hosted git repo, nothing else to supply.

A volume's **scope** is `local` (a project's own volume, created with its project,
with code + data) or `shared` (usable across projects; one you create as shared holds data only:
create it with no `code`, which is refused for it). A volume's name is unique among
its owner's volumes of the same scope (a second one is refused:
"You already have a shared volume named ..."); a project's volume takes the first
free name like its project's, and keeps it when the project is renamed.

**Change to shared.** `PATCH /volumes/:id {"scope":"shared"}` (`update_volume`)
changes a project's volume to a shared one, by whoever may edit the project: it is
then used everywhere by its permissions, stays the project's own there (same path,
code and data writable), and is kept when the project is deleted. It CANNOT be
undone: get the user's yes first.

**Mount.** Each time a workspace (or job run) starts it mounts its project's
volume at `/volumes/local/<name>`, always, and only the shared volumes chosen for
it (`sharedVolumeIds` on create, or `PATCH` to change from the next start or run;
none unless chosen, and never two of one name; `GET $BASE/volumes/available-shared?projectId=<id>` lists
the ones the user may choose) at `/volumes/shared/<name>`, each as
`code/` (only when the volume has code; read-only under `/volumes/shared`) and
`data/` (e.g. `/volumes/local/my-proj/code`, `/volumes/shared/datasets/data`). The volume's
own folder is read-only (workspaces, jobs and apps, root included): a write there fails with
`Read-only file system`, so write into `code/` or `data/`. A chosen volume the user may not mount is refused
by name; one its owner later takes away is dropped from the choice, and the user's
reads and writes of it are refused at once. What was not synced of a shared volume
removed from a workspace is in `/workspace/not-synced/<name>/{data,code}` after its
next start: sync before removing one. Where the user may only read a volume, a write
to it fails with `Read-only file system`. `data/` mounts at its latest version, before the IDE, the
job's command, or a compute cluster's coordinator and workers start: from their first moment it lists
every file (a cluster is ready, and a worker joins it, only once its `data/` is mounted). A job run's or an app's
`data/` then shows the files others save while it runs (another job, an app, a workspace's Sync) within about
10 seconds of its next look at the folder: a new file appears, a newer version replaces the old, a deleted file
goes; a workspace's `data/` shows its start and its last Sync. Another project's volume mounts only once changed to shared.

**Sync.** The project volume's code half is plain git: in the workspace terminal
`git commit`, `git push`, and `git pull` work with no credential prompt (the
platform authenticates you). For a `github` or `azure-devops` volume this syncs to that external repo.
The data half versions per file: on sync, each file written or overwritten gets a
new version of just that file. Unsynced work (code edits, local commits, data
writes) survives stop, start and restart; only **deleting** the workspace loses
it. Until synced it is also not on the durable volume, not visible to anyone
else, not versioned, and not what an app deploy builds from. `POST
/workspaces/:id/sync` (section 1) does both halves: commits and pushes the
project volume's code on the branch checked out in the workspace (shared volumes'
code is read-only) and records the changed data files of every mounted volume as new
versions; then each `data/` shows the latest version of every file, so data others
saved appears at each Sync (and at start), never only after a restart. Sync before
deleting a workspace, handing work off, running a job on the data, or deploying an
app from the volume, and to pick up others' newer data. A sync runs in the
background: wait for `GET /workspaces/:workspaceId/syncs/:id` to say `completed`
before any of those (a cancelled or cut-off sync keeps what it committed; the next
one carries on). Others' newer code comes down with `git pull`.

**What a sync did not save.** Read its result before saying work is saved: tell the
user each item and its reason, fix what it names, and sync again.
- `code.notSaved`: repositories inside the code folder (a folder with its own `.git`).
- `code.branch` is not the volume's own `branch`: the code is saved, but apps and new
  workspaces do not see it until it is merged into the volume's own branch.
- `code.error`: why the code is not on the volume, and what to do.
- `data.skipped`: files left for a later sync (still being written, an open database).
- `data.error`: why the data was not saved. `data.refreshError`: why `data/` here does
  not show the volume's latest versions.
- "the workspace's disk is full: delete files, or choose a larger /workspace size":
  delete files, or grow it (`workspaceVolumeSize`, section 1).

**Sync conflicts (as on GitHub).** If the volume's code changed on the same lines
since the workspace's last sync, that volume's sync result is `code.conflict: true`
with `code.files` and `code.sides` `[{path, byHand, mine, theirs}]` (what each side
did: `changed`, `added`, `deleted` or `absent`): nothing is overwritten; the merge
waits for a decision. Per file,
`POST /workspaces/:id/sync/resolve {volumeId, path, take: "mine"|"theirs"}`, or,
for a text file (`byHand` true), merge it by hand in the clone (remove the conflict
markers); `GET /workspaces/:id/sync/conflicts` lists what is left. Then sync again to finish the
merge, or `POST /workspaces/:id/sync/abort {volumeId}` to cancel it. Ask the user
which version to keep; never pick for them.

`resolve_workspace_sync_conflict` (`POST .../sync/resolve`) and
`list_workspace_sync_conflicts` (`GET .../sync/conflicts`) are for these code
merges only; they know nothing of data conflicts.

**Data conflicts.** A workspace works on `data/` like a regular folder; nothing
reaches the volume until a Sync, so a Sync is the only point a data conflict can
happen. A data file this workspace changed, deleted or renamed that someone else
also saved or deleted on the volume since the version the workspace worked from
is not saved: nothing is overwritten, and every other file is saved as usual.
Nothing about the conflict is kept after that sync. Data conflicts leave the
workspace's `syncStatus` `"unsynced"` (only a code merge makes it `"conflict"`).

1. Read the ended sync with `get_workspace_sync` (`GET
   /workspaces/:workspaceId/syncs/:id`). Each volume's `result.data.conflicts` is
   `[{path, kind, theirs: {version, deleted, updatedBy, updatedByName?, updatedAt},
   mine?: {size, mtime}, movedTo?, suggestedName, choices}]`. `kind` is what this
   workspace did: `changed` (wrote the file), `moved` (renamed a stored file onto
   this name) or `deleted` (deleted it, or renamed it away; `movedTo` is then its
   new name). `theirs` is what the volume has now; `deleted: true` means someone
   deleted the file. `suggestedName` is a name no file has (`report.csv` becomes
   `report-mine.csv`). `choices` lists the `take` values accepted for that file.
2. ASK THE USER what to do with each file. Show the path, who changed it on the
   volume and when, and the choices: for a changed or moved file, override, save
   with a different name (offer `suggestedName`, let them change it), or leave it;
   for a deleted file, delete anyway, keep the file, or leave it. Never choose for
   them, and never pick a default to save time.
3. Call `sync_workspace` (`POST /workspaces/:id/sync`) with `dataChoices`, one
   item per file the user decided: `{volumeId, path, take, name?, version}`, where
   `version` is the `theirs.version` you showed them.
   - `take: "override"`: the workspace's file is saved as the next version (theirs
     stays in the file's version history); for a file the workspace deleted, the
     deletion is made.
   - `take: "rename", name: "<path relative to data/>"`: the workspace's file is
     saved under that new name; the volume's version stays under the original name.
   - `take: "keep"` (only a file the workspace deleted or moved away): the deletion
     is taken back and the volume's version shows.
4. Read that sync too. `result.data.choiceErrors: [{path, error}]` lists choices
   refused (the new name exists, or the file changed on the volume again since the
   version shown); such a file is in `conflicts` again with the new `theirs`. Ask
   the user again; do not retry on their behalf.

A file the user leaves undecided gets no item: it stays unsaved in the workspace
and the next Sync checks it again. Version history keeps every version; a choice
only decides which one is the latest. `sync_workspace` answers `409`
`data-conflicts-locked` while someone else is deciding data conflicts on one of
those volumes in the dashboard: tell the user and try again once they are done.
Also: a file another workspace deleted from the volume goes from this workspace
too at the next Sync, if this workspace had not changed it.

**Uploads to a volume.** `PUT /volumes/:id/data/files/content` takes an optional
`baseVersion` (the file's version you started from; `0` means no such file).
If the file has another version on the volume now, nothing is written and the
answer is `409` with `code: "data-conflict"` and `conflict: {path, kind, theirs,
suggestedName, choices}`: at once when the upload opens, or from the upload's
Job read (`GET /volumes/:id/data/jobs/:jobId`) when the file changed while the
bytes were sent. Ask the user: override (upload again with `baseVersion`
= `theirs.version`, or `0` when `theirs.deleted`), save under another name (such
as `suggestedName`), or cancel. Without `baseVersion` the upload writes over
whatever version is there.

**Edits over REST.** Writing or deleting a data file takes the same `baseVersion`
(an integer), and a code file its own (a string): the `version` you read, or `0` /
`"0"` to create a file only where there is none. Send it on every edit of a file you
read. Another version there by now answers `409` and nothing is written: read the file
again and make the change there. Never write back a file whose `isUtf8` is `false`
(its text is in another encoding, and `content` is not all of it).

**Data Jobs.** An upload, a fetch from a URL and a folder delete answer `202` at
once with a data Job `{ volumeId, jobId, kind, status }` and a `Location` header
naming it. Follow it with `GET /volumes/:id/data/jobs/:jobId?wait=25` (the answer
comes as soon as the Job ends, or after 25 seconds while it runs; ask again)
until `status` is `succeeded` (its `result`) or `failed` (its `error`). The
Python SDK does this for you.

**Job runs and apps.** Nobody Syncs a job run or an app, and both use volumes the
same way: `code/` is mounted read-only (the code as last synced; writing there
fails), `data/` opens at its latest version, read and write, and every file
written there is saved as a new version before closing it returns (a rename or
delete before it returns; files closed at the same time are saved together; a
close waits through a platform restart; a file that cannot be saved, e.g. on a
full disk, fails its close with an I/O error). A run mounts its project's volume and the shared
volumes; an app mounts the shared volumes picked for it (`volumes` on the app,
`references/apps.md` section 4). Write results to `data/`, scratch to `/workspace`.

**Scope.** Project volumes can only be used within a project; shared volumes can
be used anywhere. Workspaces and project jobs use the project's own volume plus
shared volumes. Apps, fine-tuning (dataset and output), AutoML (dataset and
output) and Data Forge exports take SHARED volumes only: a project volume is
refused (400 naming it as a project volume). To use project data there, copy it
to a shared volume, or change the project's volume to shared.

**Share.** The platform's one sharing shape: `GET /volumes/:id/permissions` (owner,
members, visibility), `POST /volumes/:id/permissions/members` `{ userId, role }`
(`editor` reads and writes its data, `user` only reads it), `DELETE
/volumes/:volumeId/permissions/members/:userId`, and `PATCH /volumes/:id/permissions`
`{ "visibility": "public" | "private" }`. A shared volume shared with
someone is theirs to choose anywhere (any project's workspaces and jobs, apps,
fine-tuning, AutoML, Data Forge). A volume used only in its project is shared only
with people who may use that project (`409` otherwise), until it is changed to
shared. Whether a volume can be
shared with someone in another organization depends on your Strongly
installation: where it can, the sharee reads or writes the data from their own
workspace with no extra credential setup; where it cannot, the people you may
share with are the ones in your organization.

**POSIX on `data/`.** The mount keeps a file's mode (`chmod`; a folder's when it
is not `755`), symbolic links (relative or absolute) and a file's modification
time (`os.utime`), all versioned with the file and shown again after a restart, so
`shutil.copy2`, Python virtual environments and package installs work on it. `chown` is accepted
and not stored (everything is the running user's); hard links (`os.link`) work: a
second name of the same stored file (one content and history, a write shows through
every name, `st_nlink` counts the names, unlinking removes one name, the last name
deletes the file; uv's cache persists through link + unlink), and linking a folder
or a symbolic link is `EPERM`; `renameat2(RENAME_NOREPLACE)` (`mv --no-clobber`, uv
and lock-file saves) works, `EEXIST` when the target exists, and
`RENAME_EXCHANGE` is `EINVAL`; a folder's times are not versioned; `statfs` reports
the local storage holding unsaved writes. SQLite is never saved half-written: a
workspace Sync leaves out a database (and its `-wal`/`-shm`/`-journal`) that is
open, saving it once closed; a job or app saves its files at close and `fsync`, in
order.

**Data half over REST.** The data half is fully readable and writable without a
workspace, per file: list files, read one file's version history, download a
specific version's bytes, write or upload a file as a new version, and delete
(tombstone) a file, all through the endpoints below.

| Method + path | Scope | Purpose |
|---|---|---|
| `GET /volumes` | `volumes:read` | List. Filters: `q` (name or description), `scope` (`local` or `shared`), `projectId`, `limit`, `cursor`. |
| `POST /volumes` | `volumes:write` | Create. A shared volume (the usual one): `name`, `scope: "shared"`, `description?`, no `code`. A project's volume is created with its project; one for a project that has none takes `projectId` (no `scope`) and `code` (`{ filesystemType, repoUrl?, branch?, sshKeyId? }`). |
| `GET /volumes/:id` | `volumes:read` | Get one. |
| `PATCH /volumes/:id` | `volumes:write` | Change `name`, `description` (`null` removes it), or `scope: "shared"` (a project's volume into a shared one; cannot be undone). What mounts it sees `/volumes/shared/<new name>` from its next start, run or rollout; a project's own volume keeps its name (`409`). |
| `GET/PATCH /volumes/:id/permissions` · `POST …/permissions/members` · `DELETE /volumes/:volumeId/permissions/members/:userId` | `volumes:read` / `volumes:write` | Who can reach it / visibility, share with a user, stop sharing (above). |
| `GET /volumes/:id/data/files` | `volumes:read` | List data-half files. Each entry: `{ path, name, size, version, updatedAt, updatedBy, kind, mode, mtime, target }` (`version` is that file's head; `kind` `file` or `symlink`, folders are not listed; `mode` the permission bits; `mtime` epoch seconds or null; `target` a link's target). |
| `GET /volumes/:id/data/files/versions` | `volumes:read` | One file's version history, newest first, each with its `kind`, `mode`, `mtime`, `target`. Query `path`. |
| `GET /volumes/:id/data/files/content` | `volumes:read` | Download a file of any type and size: the answer IS the file's bytes (`application/octet-stream`, streamed, with `Content-Length` and a `Content-Disposition` naming it). Query `path`, optional `version` (default latest). |
| `GET /volumes/:id/data/files/text` | `volumes:read` | Read a TEXT file as JSON: `{ volumeId, path, version, size, content, isBinary, tooLarge, isUtf8 }`. A binary file or one over 2 MB has `content: null` (download its bytes instead). Query `path`, optional `version`. STAN tool `read_volume_data_file`. |
| `POST /volumes/:id/data/files` | `volumes:write` | Write a TEXT file as a new version. Body `path`, `content` (text), optional `message`, `baseVersion`. |
| `PUT /volumes/:id/data/files/content` | `volumes:write` | Upload a file of any type and size as a new version, in one request: the body IS the file (`Content-Type: application/octet-stream`), or `multipart/form-data` with one file part (`curl -F`). Query `path`, optional `message`. Streamed and stored as it arrives (no size cap, no base64); identical chunks are stored once, so the same file again keeps its version (`changed: false`). Answers `202` with the ingest Job (`kind: "ingest"`); its `result` is `{ path, version, changed, deleted, sizeBytes, sha256 }`. A connection that ends early commits nothing: send it again. |
| `POST /volumes/:id/data/uploads` | `volumes:write` | Open a **resumable upload** of one file, for a large file or a connection that may drop. Body `path`, optional `size` (sizes the parts), `baseVersion`, `message`, `contentType`. Answers `201` `{ _id, volumeId, path, jobId, status, partBytes, maxParts, expiresAt, size, partsReceived, bytesReceived }`. |
| `PUT /volumes/:volumeId/data/uploads/:uploadId/parts/:partNumber` | `volumes:write` | Send (or send again) part 1 to 10000: the body is its bytes (`Content-Type: application/octet-stream`) with `Content-Length` and `Content-Digest: sha-256=:<base64 of its SHA-256>:`. Every part but the last is exactly `partBytes` long. `400 digest-mismatch`: its bytes changed on the way, send it again. Sending a part again replaces it. Answers `{ partNumber, sha256, size, uploadedAt }`. |
| `GET /volumes/:volumeId/data/uploads/:id` · `…/:id/parts` | `volumes:write` | The upload as it stands; the parts it holds, cursor-paged (`limit`, `cursor`). To resume: send the parts not listed, then complete. |
| `POST /volumes/:volumeId/data/uploads/:id/complete` · `…/abort` | `volumes:write` | Complete: the file made from exactly the parts received, `202` with its ingest Job (ONE new version; completing again answers the same Job); `409 parts-incomplete` names `missingParts`. Abort: nothing written, parts removed. An upload not completed in 7 days expires (`410 upload-expired`). Python: `client.volumes.upload_file_resumable(vol, "big.bin", "data/big.bin")` (retries each part; `upload_id=` resumes). |
| `POST /volumes/:id/data/fetches` | `volumes:write` | Download a file from a public https URL into the data half (the platform downloads it). Body `url`, optional `path` (default the URL's file name) and `message`. A URL that is not https or not on the public internet is refused at once (400); every redirect is checked again. Answers `202` with the fetch Job (`kind: "fetch"`); its `result` is `{ path, version, changed, sizeBytes, sha256 }`. STAN tool `import_volume_data_file_from_url`. |
| `GET /volumes/:id/data/jobs/:jobId` | `volumes:read` | A data Job as it stands: `{ volumeId, jobId, kind, status, result?, error? }` (`kind` `ingest`, `fetch`, `assemble` or `folder-delete`; `status` `uploading`, `running`, `succeeded` or `failed`). Query `wait` (0 to 25 seconds) answers as soon as it ends. `409 data-conflict` for an ingest the volume moved on from (nothing written). STAN tool `get_volume_data_job`. |
| `DELETE /volumes/:id/data/files` | `volumes:write` | Delete (tombstone) a file. Query `path`, optional `message`, `baseVersion`. |
| `DELETE /volumes/:id/data/folders` | `volumes:write` | Delete (tombstone) every file under a folder, at any depth, in one operation (e.g. an AutoML job's output `automl/<job id>`). Query `path`, optional `message`. Answers `202` with the folder-delete Job (`kind: "folder-delete"`); its `result` is `{ path, deleted }`, and it fails saying so when the folder has no files. |
| `GET /projects/:id/volumes` | `projects:read` | The volumes that belong to a project (its project volume). |
| `GET /volumes/:id/code/files/content` | `volumes:read` | One code file: `{ path, ref, size, version, content, isBinary, tooLarge, isUtf8 }`. Query `ref` (a branch or commit), `path`. |
| `PUT /volumes/:id/code/files/content` · `DELETE /volumes/:id/code/files` | `volumes:write` | Write or delete a code file, committed as you. `path`, `content` (write), optional `branch`, `message`, `baseVersion` (a string). |
| `POST /volumes/:id/code/branches` | `volumes:write` | Create a branch: `name`, optional `from`. `409` when the name is taken or clashes with a branch (`fix` and `fix/login`). |
| `DELETE /volumes/:id` | `volumes:write` | Delete, with every version of its files; it cannot be restored. Refused while something uses it, naming it (`GET /volumes/:id/deletion-impact` says so first). |

```bash
# Create a shared volume: data only, no code.
VOL=$(curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' \
  -d '{"name":"datasets","scope":"shared","description":"team data"}' \
  "$BASE/volumes" | jq -r '.data._id')

# Choose it for a workspace or job (sharedVolumeIds): it mounts at
# /volumes/shared/datasets/data at the next start or run.

# Upload a local file of any size (curl -T streams it from disk; one request),
# then follow its ingest Job until it has committed the file.
JOB=$(curl -s "${auth[@]}" -H 'Content-Type: application/octet-stream' -T train.parquet \
  "$BASE/volumes/$VOL/data/files/content?path=datasets/train.parquet" | jq -r '.data.jobId')
# A form upload works too: curl -X PUT -F "file=@train.parquet" (no Content-Type header).
until STATE=$(curl -s "${auth[@]}" "$BASE/volumes/$VOL/data/jobs/$JOB?wait=25" | jq '.data') \
  && jq -e '.status == "succeeded" or .status == "failed"' <<<"$STATE" >/dev/null; do :; done
jq '.result // .error' <<<"$STATE"

# List the data-half files, each with its own head version.
curl -s "${auth[@]}" "$BASE/volumes/$VOL/data/files" | jq '.data'

# Download a file of any size to disk (streamed; one request).
curl -s "${auth[@]}" -o train.parquet \
  "$BASE/volumes/$VOL/data/files/content?path=datasets/train.parquet"
```

From Python: `client.volumes.upload_file(vol_id, "train.parquet", "datasets/train.parquet")`
streams the file the same way and waits for its Job (`write_data_file` for text or small
in-memory bytes; `fetch_data_file_from_url` downloads a public https file into the volume;
`delete_data_folder` waits for its Job too);
`client.volumes.download_file(vol_id, "datasets/train.parquet", "train.parquet")` saves one
to disk a block at a time (`read_data_file` returns a small file's bytes).

---

## 6. Code sessions

A code session is the user's own workspace with a coding-assistant CLI installed
(Claude Code by default, or `codex`). It runs in a fresh standalone workspace, in a new
workspace inside an existing project (`projectId`), or attached to an existing
code-session-enabled workspace (`workspaceId`). Give the coding agent each task as ONE
non-interactive command in the workspace (`POST /workspaces/:id/execute`, below): the
command ends when the task ends and its output is the agent's result. The interactive
terminal (`POST /code-sessions/:id/inputs`, `GET /code-sessions/:id/output`) is the
person's own.

| Method + path | Scope | Purpose |
|---|---|---|
| `POST /code-sessions` | `code-sessions:write` | Create or resume. One that cannot start answers `status` `error` with why in `error`: tell the user. Required: `projectName`, `projectDescription`. Optional: `projectId`, `workspaceId`, `assistant` (`claude-code` default or `codex`), and the new workspace's size (`environmentId` or `customResources`). A NEW app build starts from the `react-starter` app template instead (below). |
| `GET /code-sessions` | `code-sessions:read` | List. `live=true` returns only resumable sessions. |
| `GET /code-sessions/:id` | `code-sessions:read` | Get one, including `provisioningStep`; polling drives the provisioning transition. |
| `GET /code-sessions/:id/status` | `code-sessions:read` | Focused lifecycle status. |
| `POST /code-sessions/:id/inputs` | `code-sessions:write` | Type `text` into the session's interactive terminal (the person's own terminal). A task for the coding agent runs as one command instead: `POST /workspaces/:id/execute` (below). |
| `POST /code-sessions/:id/login` | `code-sessions:write` | Sign the session's coding agent in (Claude Code or Codex). Returns `{ state, authUrl, userCode, message }`: `url` (relay `authUrl` verbatim, and Codex's one-time `userCode`), `authenticated`, `pending` (call again) or `starting` (workspace still starting). |
| `POST /code-sessions/:id/login-codes` | `code-sessions:write` | Submit the `code` the user pasted from the auth page. |
| `GET /code-sessions/:id/output` | `code-sessions:read` | The interactive terminal's output. Use `afterSeq` for new chunks. |
| `POST /code-sessions/:id/deploy` | `code-sessions:deploy` | Ship the session's code as its ONE app: the workspace syncs its project volume, the app builds from it and deploys when built (202, the app). It builds only what that sync saved on the volume's own branch; else the app's `deployError` says why. The first deploy creates the app; later deploys update the same app. Optional `folderPath` (the folder holding `strongly.manifest.yaml`). The app's size as `POST /apps` takes it: `environmentId`, or `cpu` + `memory` (`disk` optional), `gpu`/`gpuType`; required on the first deploy (and while the app has none: an app has no default size and never takes the workspace's), else 400; a later deploy may change it (not the GPU). 409 while a deploy is starting. See `references/apps.md`. |
| `DELETE /code-sessions/:id` | `code-sessions:write` | End the session. The workspace made for it stops (files and unsynced work kept) unless another live session uses it; an attached one keeps running. |

```bash
# A new app build: the react-starter app template makes the project (its code is the
# starter app), its workspace and the code session. Poll until ready, then hand the
# assistant a build task.
SID=$(curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' \
  -d '{"name":"dashboard","description":"internal metrics UI",
       "customResources":{"cpu":"2","memory":"8GB","disk":"20GB"}}' \
  "$BASE/library/templates/platform-react-starter/use" | jq -r '.data.sessionId')

curl -s "${auth[@]}" "$BASE/code-sessions/$SID/status" | jq '.data.status'   # until ready
WS=$(curl -s "${auth[@]}" "$BASE/code-sessions/$SID" | jq -r '.data.workspaceId')
# The task as ONE command: it ends when Claude Code's task ends (Codex: codex exec
# --dangerously-bypass-approvals-and-sandbox -). 202 while it runs: follow
# GET /workspaces/$WS/executions/<_id>?cursor=<meta.nextCursor> until nextCursor is null.
jq -n --arg c "cd /volumes/local/dashboard/code && claude -p --output-format json --dangerously-skip-permissions <<'STRONGLY_TASK'
add a GET /health endpoint returning 200
STRONGLY_TASK" '{command: $c}' | curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' \
  -H "Idempotency-Key: $(uuidgen)" -d @- "$BASE/workspaces/$WS/execute"
# Then the project's own checks the same way, e.g. {"command": "cd /volumes/local/dashboard/code && npm test && npm run build"};
# deploy only once they exit 0.
```

**New or existing project.** Ask the user which. Without `projectId` the template
makes a new project named `name` whose code is the starter app. With `projectId`
(an existing project they can edit, on the Strongly filesystem) the starter app is
added to that project's code in a new folder named after `name` (`codeFolder` in
the answer, e.g. `/volumes/local/<volume name>/code/dashboard`; deploy it with
`folderPath` set to it), and the workspace and session are made in that project.
A folder that exists is refused with 409; a project whose code is on GitHub or Azure DevOps with 400.

```bash
curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' \
  -d "{\"name\":\"dashboard\",\"projectId\":\"$PID\",\"environmentId\":\"$ENV\"}" \
  "$BASE/library/templates/platform-react-starter/use" | jq '.data | {projectId, codeFolder, sessionId}'
```

Login is the user's own account: Strongly supplies no credential. Relay the
`authUrl` as a clickable link. Claude Code: take the code the user pastes back and
submit it with `login-codes`. Codex: relay `userCode` too; Codex finishes by itself
once the user approves, and the login call then answers `authenticated`.

**The `react-starter` app template is deploy-ready.** It is a verified Strongly
starter app that already solves serving behind the proxy: a proxy-safe relative
base path, the signed-in-user identity read, a `STRONGLY_SERVICES` client, and a
`/health` endpoint (see `references/apps.md`). Claude Code EXTENDS it, so you do
not hand-write the proxy recipe. `deploy` answers the session's app (202); follow it
with `GET /apps/:id` until its build and rollout ended.

### Deploy an app that needs a database (Postgres, etc.)

`POST /code-sessions/:id/deploy` builds the app from the project volume's code ALONE
(name, description and the size the deploy gives). It does NOT attach any addon, data source, or model, so the
app ships with no database unless you wire one. Do it as an explicit step, in
order:

1. Provision the store and wait for running (`references/addons.md`):
   `POST $BASE/addons {label, type:"postgres", cpu, memory, disk}`, then poll
   `GET $BASE/addons/:id/status` until running. (`postgres`, not `postgresql`.)
2. Build the app to READ its connection from `STRONGLY_SERVICES`, never hardcode a
   host or key; `react-starter` already reads it (see `references/apps.md` section 4).
3. Deploy the session, capture `appId` from the response, and poll the app build
   and pod to healthy (`references/apps.md` section 2).
4. Attach the store to the app, then REDEPLOY so it takes effect. Add the addon id
   to the app definition with either `POST $BASE/addons/:id/connections` `{"appId"}` or
   `PATCH $BASE/apps/:appId` `{"addons":["<id>"]}` (`references/addons.md` section 7).
   Both update the app DEFINITION only. `STRONGLY_SERVICES` is generated from the
   declared addons at build/deploy, so redeploy the app afterwards
   (`POST $BASE/apps/:appId/deploy`, then poll to healthy) for the running pod to
   see the store under `STRONGLY_SERVICES.services.addons.<type>` (match on
   `configId`; see `references/apps.md` section 4).

The cleanest path is to declare the addon id when you build, so the first deploy
already has it and there is no second round trip: for a bundle you build yourself,
`POST $BASE/apps/import` with `metadata={"addons":["<id>"]}` (`references/apps.md`
section 4); for a marketplace-style app whose users pick the database in the deploy
wizard, declare it in `deploy.json` `addons[]` (`references/marketplace.md` section 7). The
code-session `deploy` builds from code alone and takes no addon list, which is why a
DB attached to a session-deployed app needs the connect-then-redeploy step above.

---

## Checklist
- [ ] Workspace `environmentType` is exactly `jupyter`, `vscode`, `rstudio`, or `custom` (custom requires an `environmentId` whose image runs its IDE, on `customPort`).
- [ ] Size a workspace with a saved `environmentId` (list `/environments`) or `customResources`; do not spell out both.
- [ ] After create / start, poll `GET /workspaces/:id/status` until running before use; never claim success on the create call.
- [ ] Custom-image environments: poll `GET /environments/:id` for `build_status: "success"` before binding.
- [ ] Attach a Ray / Dask / Spark cluster via the `cluster` object on `POST /workspaces`, not a separate endpoint.
- [ ] A size is the whole workload (helpers come out of it); check `GET /compute/pools` `allowedSizes` (`maxCpu`, `maxMemoryGib`, `maxDiskGib`, `maxGpus`) before a large size, since a bigger one is refused 400.
- [ ] Volumes: a project's volume has a git code half and a per-file versioned data half and is created with its project; a shared volume holds data only (create with `name` and `scope: "shared"`, no `code`). Code is written only by the people who can edit the volume's project. A project's volume is used only in its own project until it is changed to shared (never undone); a shared volume is usable anywhere (any project's workspaces and jobs, apps, fine-tuning, AutoML, Data Forge) by its owner and the people it is shared with. Every workspace mounts its project's volume at `/volumes/local/<name>/{code,data}` and the shared volumes chosen for it (`sharedVolumeIds`) at `/volumes/shared/<name>/data` (plus a read-only `code/` only for a volume that is or was a project's) on its next start.
- [ ] Before deleting a workspace: `syncStatus` is `synced`, or the user agreed to lose what is not saved.
- [ ] Code sessions: give the coding agent each task as one command (`POST /workspaces/:id/execute` with `claude -p` / `codex exec`), run the project's tests the same way until they pass, then deploy via `/code-sessions/:id/deploy` (the same app every time; the first deploy gives the app's size, `environmentId` or `cpu` + `memory`); login uses the user's own account; see `references/apps.md`.
- [ ] A code-session deploy wires NO services: to add a database afterwards, add the addon id to the app (`connect/:appId` or `PATCH /apps/:id {addons}`) AND redeploy so `STRONGLY_SERVICES` regenerates; or declare it up front (`/apps/upload` `metadata={"addons":[...]}`, or `deploy.json` for a wizard deploy). The app reads the connection from `STRONGLY_SERVICES`.
