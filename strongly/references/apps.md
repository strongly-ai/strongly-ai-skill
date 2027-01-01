# Apps

A Strongly **app** is a containerized web app (any framework) that the platform
builds, deploys, and serves **behind the Strongly proxy**. Users
reach it through the platform; the app gets the signed-in user's identity, its
connected services, and managed compute for free.

Read this when the task is: deploying/updating an app, **making an app render
correctly behind the proxy** (the single biggest source of bugs, CSS/JS not
loading, blank screen), reading the signed-in user, wiring an app to services, or
saving/serving artifacts.

> **Canonical working example: the `kanban` marketplace app.** Every proxy,
> asset, auth, and cache pattern below is taken from it. When in doubt, mirror
> kanban, it is the reference implementation that renders correctly through the
> proxy.

**Auth** follows the two-context rule in `SKILL.md`: outside Strongly you send
`X-API-Key` to `$HOST/api/v1`; inside Strongly (or from a workspace) the platform
is `$STRONGLY_API_URL/api/v1` and the bearer is auto-injected. Below, `$BASE` is
whichever applies. (This is the app talking TO the platform. Separately, the
proxy tells the app WHO the end user is, see [Identity](#identity), and that is
always a JWT, never an API key.)

---

## 0. Gather requirements first (ASK the user, don't assume)

Before you scaffold, build, or deploy an app, ASK the user the questions that
decide its deploy config, rather than guessing. Wiring a service in from the start
is one deploy; discovering it was needed later is a rebuild. At minimum:

- **Does it need a database?** And what kind: relational (`postgres`, `mysql`),
  document (`mongodb`), cache (`redis`), vector, ...? A yes means provision a
  managed addon and wire it (see `references/addons.md` + §4). Never silently ship
  a stateless app the user expected to persist data.
- **Who can reach it?** Only them, everyone in their org, or the public? (maps to
  the app's permissions: `POST /apps/:id/permissions/members` `{ userId, role }`
  per person, `PATCH /apps/:id/permissions` `{ "visibility": "public" }` for
  everyone; the manifest has no permissions field).
- **Does it call AI models?** Chat, embeddings, speech, image, ...? If so, which
  models to wire through the AI Gateway (see §4 + `references/ai-gateway.md`).
- **Does it read data the user already has** (an existing database, warehouse, or
  bucket)? That is a data **source**, not a new addon (see `references/datasources.md`).
- **Rough size and always-on?** Resources, and whether it must run 24/7. A
  small web app runs at `cpu` `0.5` and `memory` `1GB`, the least to suggest: a
  size not more than the platform's own share beside the app is refused, naming
  that share.

Confirm these up front so the app is scaffolded and deployed with the right
services wired the first time. If the user's request is ambiguous ("build me a
todo app"), ask the database/access questions before you start, not after.

---

## 1. Serve correctly behind the proxy  ← get this right first

An app is reached **only** through a platform proxy at a relative base path,
never on a bare origin, in both places it runs:

| Where | Base path |
|---|---|
| Deployed (Apps), no apps domain | `/api/proxy/<app id>/` (`STRONGLY_URL` is `/api/proxy/<app id>`) |
| Deployed, on a platform with an apps domain | the root `/` of `https://<slug>.<apps domain>/` and of each active custom domain `https://<hostname>/`; paths pass through unchanged. `STRONGLY_URL` is `''`; `<base href="/">` is injected into HTML pages without a `<base>`; the platform's pages are `/_strongly/sign-out`, `/_strongly/sign-out.js`, `/_strongly/session` |
| Running in a workspace while you build it | `/api/workspace-proxy/<workspace id>/port/<port>/` (a workspace sets no `STRONGLY_URL`) |

Where a deployed app opens is `address` from `GET /apps/:id`; never build it. On a
platform with an apps domain (the admin's `APPS_DOMAIN`) every app is its own
origin: signed-in users are signed in to it through Strongly on their first page
load there, its own cookies, `localStorage`, IndexedDB and service workers work,
and its pages can never use the viewer's Strongly session. The platform's own
host then serves no app content to anything that comes through its load balancer:
a page load of `<platform>/api/proxy/<app>/x` is redirected (`303`) to
`https://<slug>.<apps domain>/x`; every other request (API key, token, cookie or none)
answers `409` JSON naming `appUrl`; a websocket upgrade `403`.

Calling an app from code (not a browser):
- A script or the SDK outside the platform uses its `address` and sends `X-API-Key`.
- A workload inside the platform (a job, a workspace, a workflow node, an agent,
  another app) calls `$STRONGLY_API_URL/api/proxy/<app id>/...` with no auth
  header, the same on every platform, with or without an apps domain: the
  platform signs the call as the workload's owner, it stays inside the platform,
  and the app is served to that owner by the app's sharing (`403` for an owner it is not shared with). Never call the app's
  `address` from a workload: that goes out through the internet and carries no
  identity.

A browser's Strongly login cookie is never accepted at the app's address. On the
app's own host, `/api/proxy/<app id>/x` still names the app path `/x`: a page load
is redirected (`308`) to `/x`, any other request is served at `/x` (an app built
with the old prefix keeps loading its assets until rebuilt).

Never hard-code `/api/proxy/<app id>`: build every link, asset path, router
basename, redirect and client API base from `STRONGLY_URL` only; the platform
sets it. It is set right for the install at image build time (build arg) and at
run time (environment): `''` (empty) on a platform with an apps domain (the app is
served at the root of its own host), `/api/proxy/<app id>` without one. An empty
`STRONGLY_URL` means "served at the root", not "missing". `STRONGLY_HOST` is the
platform URL and `STRONGLY_APP_ID` the app id. A value your app or a client sets
for any of these three is overwritten by the platform.

Facts that drive everything:

- The proxy **strips its prefix** before the request reaches your app: the
  browser asks for `/api/proxy/app-xyz/assets/x.js`, your app receives
  `/assets/x.js`. (At the root of the app's own host there is no prefix to strip.)
- Use `STRONGLY_URL`; the platform sets it. Read it once at startup and build
  every URL from it. A workspace sets no `STRONGLY_URL`, `STRONGLY_HOST` or
  `STRONGLY_APP_ID`; there the app runs at
  `/api/workspace-proxy/<workspace id>/port/<port>/`. Every workspace, job and
  app has `STRONGLY_API_URL` for API calls and `STRONGLY_BASE_URL`, the public
  address, for full links.
- Calls to platform services (`STRONGLY_API_URL`, the gateway) go through the
  platform's connection, which keeps HTTP/1.1 connections open (idle 600s, says
  `Connection: close` whenever it closes one): use the HTTP client's normal
  connection pool; never open a connection per call. Streams (SSE) and
  WebSockets pass through as written.
- Listen on **`PORT`**, else 3000: a deployed app gets `PORT` from the platform;
  in a workspace 8080 is taken by VS Code, so run on 3000 (or another free port)
  and open `$STRONGLY_BASE_URL/api/workspace-proxy/$STRONGLY_WORKSPACE_ID/port/3000/`
  (with its trailing slash; without it the platform redirects there). Only the workspace's owner can open its
  port URLs (as only they can open the workspace), signed in to the platform:
  it is for testing while you build, not for sharing; deploy the app to share it.

The failure everyone hits: a SPA built for `/` emits root-absolute asset URLs
(`/assets/x.js`), which under the proxy prefix resolve wrong → **blank page, or
CSS/JS 404, or the opaque "Importing a module script failed."** The kanban recipe
below eliminates all of it. Do every step, they are load-bearing.

### 1a. Build with a RELATIVE base (Vite)

```ts
// vite.config.ts
export default defineConfig({ base: './', /* … */ });
```

`base: './'` makes Vite emit **relative** asset URLs (`./assets/x.js`) instead of
`/assets/x.js`, so they resolve under any prefix.

### 1b. Client: take the base from STRONGLY_URL, served by your server

Do **not** read `import.meta.env.BASE_URL` for runtime paths (it is `'./'` and
silently produces a blank app), and do not parse it out of `location.pathname`.
The server (1c) puts `STRONGLY_URL` into the page as `window.__RUNTIME_CONFIG__.BASE_PATH`;
that one value is the router basename, the API base and every link prefix:

```ts
// runtimeBase.ts
export const BASE = window.__RUNTIME_CONFIG__.BASE_PATH;  // STRONGLY_URL: '' or /api/proxy/<app id>
export const BASENAME = BASE || '/';                     // router
export const API_BASE = `${BASE}/api`;                   // fetch base
```

```tsx
<BrowserRouter basename={BASENAME}>…</BrowserRouter>
// fetch(`${API_BASE}/boards`)  ->  /api/proxy/app-xyz/api/boards without an apps
//   domain, /api/boards at the root of the app's own host
```

### 1c. Server: serve assets, require the prefix, don't hand HTML to the module loader

The single-container pattern (kanban `Dockerfile`): `vite build` → copy `dist` to
`server/public`, node serves static **and** API on one port.

```js
// Static BEFORE auth (assets must not require a login). Proxy already stripped
// the prefix, so serve at /assets, not /<prefix>/assets.
app.use('/assets', express.static(path.join(pub, 'assets'), { maxAge: '1d', etag: true }));
app.use(express.static(pub, { index: false }));           // favicon, etc.
app.use('/api', apiLimiter, authMiddleware, apiRouter);   // API auth AFTER static

// The base path, read once at startup. The platform sets STRONGLY_URL: '' at the
// root of the app's own host (apps domain), /api/proxy/<app id> without one.
const BASE = process.env.STRONGLY_URL ?? '';

// A static-looking path that reaches the SPA fallback does NOT exist on disk.
// Returning index.html (HTML) for a `.js` request is what makes the browser throw
// "Importing a module script failed", it asked for JS and got a document. This
// happens right after a redeploy when a cached shell requests OLD chunk hashes.
// 404 them so it fails cleanly instead of masquerading as a crash.
const STATIC = /\.(?:js|mjs|css|map|json|png|jpe?g|gif|svg|ico|webp|avif|woff2?|ttf|eot|wasm)$/i;
app.get('*', (req, res, next) =>
  (req.path.startsWith('/assets/') || STATIC.test(req.path))
    ? res.status(404).type('text/plain').send('Not found') : next());

// SPA fallback: hand the base to the client, rewrite asset paths to it, and
// NEVER cache the shell (it names hashed chunks; a cached shell + new build = the
// stale-shell error above). The hashed chunks themselves stay immutably cached.
app.get('*', (req, res) => {
  let html = fs.readFileSync(path.join(pub, 'index.html'), 'utf8');
  const cfg = JSON.stringify({ BASE_PATH: BASE }).replace(/</g, '\\u003c');
  html = html
    .replace('</head>', `<script>window.__RUNTIME_CONFIG__=${cfg}</script></head>`)
    .replace(/(src|href)="\.?\/assets\//g, `$1="${BASE}/assets/`)
    .replace(/href="\.?\/favicon/g, `href="${BASE}/favicon`);
  res.set('Cache-Control', 'no-store').send(html);
});
```

Always expose `GET /health → 200`, and listen on `PORT`, else 3000:

```js
app.listen(Number(process.env.PORT || 3000), '0.0.0.0');
```

### 1c checklist (why each line exists)
- `base: './'` → assets are relative, not root-absolute.
- Static served at `/assets`, **before** auth → CSS/JS load without a login.
- Base from `STRONGLY_URL` (the platform sets it), read once at startup → never a hard-coded `/api/proxy/<app id>`.
- `PORT`, else 3000 → 8080 is VS Code's in a workspace.
- 404 static-looking paths in the fallback → kills "module script failed".
- Asset paths rewritten to `STRONGLY_URL` → every asset resolves under the base.
- `Cache-Control: no-store` on the shell → no stale-shell after redeploy.

### 1d. Build pitfalls that fail a deploy
- **Node in the generated Dockerfile.** Without your own `Dockerfile`, a Node,
  React or fullstack app builds `FROM node:22.23.4-alpine` (the patched October
  2026 Node.js security release). An app that ships its own `Dockerfile` is built
  from it as written: base it on a patched Node (`node:22.23.4-alpine` or later),
  never Node 18 or 20, which are end-of-life and get no security fixes.
- **Express 5** (the current release): `app.get('*', ...)` crashes
  at start ("Missing parameter name"). Use `app.get('/{*splat}', ...)` or a final
  `app.use((req, res) => ...)` for the SPA fallback.
- **`.gitignore` decides what is built.** A volume, GitHub or Azure DevOps
  source builds what is committed: anything ignored (`dist/`, `build/`, `.env`, a
  generated file) is not in the build. Build artifacts inside the `Dockerfile`, set settings as the
  app's environment variables (not an ignored `.env`), and commit
  `package-lock.json`, which the build installs from.

### 1e. Where an app keeps its data

A deployed app runs as user 1000 and cannot write in its own folder, which
belongs to root: `mkdir` or a database file beside the code (`/app/data`,
`./app.db`) ends it at the start with `EACCES: permission denied`. Files outside
a volume are also gone with every new version and restart. So:

| The data | Where it goes |
|---|---|
| Must be kept (records, uploads) | A managed database (`references/addons.md`), or files on a **shared volume** |
| May be lost at a restart (cache, temporary files) | `/tmp` |

For files, read the folder from an environment variable and put a writable
default in the `Dockerfile` (`ENV DATA_DIR=/tmp/data`), so the first version
starts before its volume is there. A shared volume is at
`/volumes/shared/<volume name>/data`. It needs a `disk` of more than 2 GB, since
the volume's own cache takes 2 GB of it: use `5GB` or more. In order:

1. Create the app with `cpu`, `memory` and that `disk`.
2. Create the volume: `create_volume`, `scope` `shared`.
3. `update_app` with `volumes` (its id) and `environmentVariables`
   (`DATA_DIR`: `/volumes/shared/<volume name>/data`). The running app rolls out
   with both at once.

An app that writes its own files (SQLite, a JSON file) runs as one instance: two
would overwrite each other's data. Use a database for more.

---

## 2. Deploy an app via the REST API

An app builds from one of four **sources**, then deploys the built image:

| Source | When | How |
|---|---|---|
| **Volume** | The code is on a Strongly volume kept on the **Strongly filesystem** (anything under `/volumes/` in a workspace, by default) | `bundleSourceType: "volume"`, `bundleSource: {volumeId, folderPath?}` |
| **Upload** | The code is anywhere else you can zip it (a workspace folder outside `/volumes/`, your laptop) | multipart `POST /apps/import` (below) |
| **GitHub** | The code is on a **GitHub-backed** volume, or the user asks to build from a GitHub repo | `bundleSourceType: "github"`, `bundleSource: {repoUrl, branch, sshKeyId, subdirectory?}` |
| **Azure DevOps** | The same for a volume or a repo on Azure DevOps | `bundleSourceType: "azure-devops"`, the same `bundleSource` |

**Choose the source from where the code is, before anything else:**

1. **Under `/volumes/`: ask the volume, not git.** Run `pwd`. If it is inside
   `/volumes/<scope>/<volume name>/code`, the code is on that volume. Do NOT
   decide from `git remote -v`: a volume's code dir is always a git checkout, so it
   always shows a remote. Read the volume instead (`GET /volumes`, match the
   name, look at `code.filesystemType`):
   - `strongly` (the default): deploy from the **volume**. No repository
     elsewhere, SSH key or zip is involved; never ask the user to set up SSH or push
     to GitHub or Azure DevOps.
   - `github` or `azure-devops`: the volume's code lives there. Deploy with the
     source of that name using that volume's own `code.repoUrl`, `code.branch` and
     `code.sshKeyId` (the key is already registered; it is how the volume
     clones). Push the workspace's changes first (the workspace Sync).
2. **Not on a volume: upload a zip.** Zip the app folder and upload it. (Or, to
   keep rebuilding from the workspace, move the code into a volume and use 1.)
3. **A GitHub or Azure DevOps repo that is not on a volume: only when the user
   asks.** It needs an SSH key the user ALREADY registered for it
   (`GET /me/github-ssh-keys`, `GET /me/azure-devops-ssh-keys`); if they have none, offer 1 or 2 rather than walking them through SSH setup.

### From a workspace's volume (recommended when you built it in a workspace)

A workspace mounts its project volume's code at `/volumes/local/<volume name>/code`
(the code you write; under `/volumes/shared/` code is read-only, and a volume created
as shared has none). That directory is a git checkout of the volume's code. The build takes the volume's code **as last synced**, so sync first:

```bash
# 1) Save the code to the volume: the workspace's Sync (commits and pushes the
#    project volume's code; also the Sync button on the workspace page) ...
#    The build reads the volume's own branch: check it out before the sync, or merge
#    into it (the sync's code.branch says which branch it saved).
#    Inside the workspace its own id is $STRONGLY_WORKSPACE_ID (the hostname is a
#    lowercased deployment name, not the id); from outside, find it by name with
#    GET /workspaces?q=<name>.
WORKSPACE_ID="${STRONGLY_WORKSPACE_ID}"
SYNC_ID=$(curl -s -X POST "${auth[@]}" "$BASE/workspaces/$WORKSPACE_ID/sync" | jq -r '.data._id')
#    The sync runs in the background: wait until it is no longer running (a build
#    started before it completes builds the old code). Then read its result: code.error
#    or code.notSaved is code the build does not have (compute.md section 5).
until [ "$(curl -s "${auth[@]}" "$BASE/workspaces/$WORKSPACE_ID/syncs/$SYNC_ID" | jq -r '.data.status')" != running ]; do sleep 2; done
#    ... or from a terminal in the workspace:
#    cd /volumes/local/my-project/code && git add -A && git commit -m "v2" && git push

# 2) Find the volume id (by name) and create the app from it. folderPath is the
#    folder inside the volume's code that holds strongly.manifest.yaml; omit it
#    when the app is the whole code. The app needs a size: environmentId, or cpu + memory.
#    The size is the whole app: it must be more than the platform's share beside the app,
#    or the request is refused naming that share.
#    To give the app data, pick SHARED volumes in "volumes" (each at
#    /volumes/shared/<name>/data): a project volume is refused (400 naming it as a
#    project volume) until it is changed to shared (compute.md section 5). Also set a
#    "disk": a volume is kept on the app's disk, and one without a disk is refused.
#    Size it with cpu/memory/disk as below: an environmentId whose environment has
#    no disk (the standard Small, Medium and Large have none) is refused volumes.
#    Building from a volume does NOT mount it: without "volumes" the app has no data/.
VOLUME_ID=$(curl -s "${auth[@]}" "$BASE/volumes" | jq -r '.data[] | select(.name=="my-project") | ._id')
APP_ID=$(curl -s "${auth[@]}" -H 'Content-Type: application/json' -X POST "$BASE/apps" -d "{
  \"name\": \"my-app\", \"cpu\": \"0.5\", \"memory\": \"1GB\", \"disk\": \"5GB\",
  \"bundleSourceType\": \"volume\",
  \"bundleSource\": {\"volumeId\": \"$VOLUME_ID\", \"folderPath\": \"apps/my-app\"},
  \"volumes\": [\"<shared volume id>\"]
}" | jq -r '.data._id')
```

### From GitHub or Azure DevOps (a volume whose code is there, or a repo the user names)

```bash
# The build clones the repo with one of the user's SSH keys for it (registered in
# their profile settings; listed here). repoUrl must be the SSH form. For a volume
# whose code is on GitHub or Azure DevOps use the volume's own code.repoUrl,
# code.branch and code.sshKeyId. A repo with no key listed: deploy from a volume or
# a zip instead. Azure DevOps: the same call with "azure-devops", a key of
# GET /me/azure-devops-ssh-keys and the repoUrl
# git@ssh.dev.azure.com:v3/organization/project/repository.
SSH_KEY_ID=$(curl -s "${auth[@]}" "$BASE/me/github-ssh-keys" | jq -r '.data[0]._id')
APP_ID=$(curl -s "${auth[@]}" -H 'Content-Type: application/json' -X POST "$BASE/apps" -d "{
  \"name\": \"my-app\", \"cpu\": \"0.5\", \"memory\": \"1GB\",
  \"bundleSourceType\": \"github\",
  \"bundleSource\": {\"repoUrl\": \"git@github.com:acme/my-app.git\", \"branch\": \"main\", \"sshKeyId\": \"$SSH_KEY_ID\"}
}" | jq -r '.data._id')
```

### From an uploaded zip

A bundle is a `.zip` of your source (a `strongly.manifest.yaml` and/or a
`Dockerfile`); keep it small.

```bash
APP_ID=$(curl -s "${auth[@]}" \
  -F name=my-app -F 'resources={"memory":"1Gi","cpu":"500m"}' \
  -F "file=@bundle.zip;type=application/zip" \
  "$BASE/apps/import" | jq -r '.data._id')
```

Put every `-F` field BEFORE `-F file=@...`: the bundle streams to the build as it
arrives, so a field after the file is refused (400).

### Then, for every source: build → deploy → running

```bash
# Poll the build to completed BEFORE deploying (pending|building|completed|failed).
curl -s "${auth[@]}" "$BASE/apps/$APP_ID/build-status" | jq -r '.data.status'      # until "completed"
curl -s "${auth[@]}" "$BASE/apps/$APP_ID/build-logs?level=error&limit=200" | jq -r '.data[].message'   # on "failed"
# Older lines: ?cursor=<meta.nextCursor> (with the same filters) until meta.nextCursor is null.
# The whole build log as a file: prints a signed download link (5 minutes, no sign-in).
curl -s -X POST "${auth[@]}" "$BASE/apps/$APP_ID/build-logs/download" | jq -r '.data.url'

# Deploy the built image, then poll until the app is healthy. The optional message is
# kept on the version the deploy records (like a commit message, at most 1,000 characters).
curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' "$BASE/apps/$APP_ID/deploy" \
  -d '{"message": "fix the checkout total"}'
curl -s "${auth[@]}" "$BASE/apps/$APP_ID/status" | jq -r '.data.rollout.status'    # until "complete" or "failed"
```

A deploy succeeded only when `rollout.status` is `complete` (the new version fully rolled out,
every replica of it ready). `status` is the serving state: an update of a running app that
fails stays `running`, because the previous version keeps serving. `rollout.status` `failed`:
`rollout.reason` says why (a crash with its exit code and last output, an image that cannot be
downloaded, a health check never answered), `rollout.rolledBackTo` the version still serving,
`rollout.logTail` the crashed run's last log lines; `deployError` is the same in one sentence.

### New versions (same app id: URL, config and permissions are kept)

```bash
# Volume, GitHub or Azure DevOps app: sync (volume), then rebuild from the app's recorded source.
curl -s -X POST "${auth[@]}" "$BASE/apps/$APP_ID/rebuild"
# ... or switch the app to another source (it becomes the app's source):
curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' "$BASE/apps/$APP_ID/rebuild" \
  -d "{\"bundleSourceType\": \"volume\", \"bundleSource\": {\"volumeId\": \"$VOLUME_ID\"}}"
# Zip app: upload the new bundle (any -F description=... goes before the file).
curl -s -X PUT "${auth[@]}" -F "file=@bundle.zip;type=application/zip" "$BASE/apps/$APP_ID/source"
# All three return 202 and build asynchronously: poll build-status to completed,
# then deploy again. The running version keeps serving until that deploy.
# An upload with -F deployWhenBuilt=true is deployed by the server when its build
# completes; -F message=... (before the file) is that deploy's message. A message
# without deployWhenBuilt is refused (400): give it to the deploy instead.
```

A large bundle, or one sent over a connection that may drop, goes as a **resumable upload**
(`apps:deploy`): `POST /apps/:id/source-uploads` `{size}` (201: `_id`, `partBytes`,
`expiresAt`), then each part `PUT /apps/:appId/source-uploads/:uploadId/parts/:partNumber`
(1 to 10000; every part but the last exactly `partBytes` long; body the part's bytes with
`Content-Type: application/octet-stream`, `Content-Length` and
`Content-Digest: sha-256=:<base64 of the part's SHA-256>:`; `400 digest-mismatch`: send it
again; sending a part again replaces it), `GET …/:id/parts` (cursor-paged
`{partNumber, sha256, size}`) to resume, then `POST …/:id/complete` `{description?,
deployWhenBuilt?, message?}` (`message` only with `deployWhenBuilt`): 202 with the app, its build started once (completing again starts no
second build); `409 parts-incomplete` names `missingParts`. `POST …/:id/abort` drops it. Not
completed in 7 days: `410 upload-expired`. Python:
`client.apps.deploy_upload_resumable(app_id, "bundle.zip", deploy_when_built=True)`.
Volume files have the same shape: compute.md.

### Version history and rollback

Every rollout that runs something new (a new build, or changed settings) records a version:
its image (`build.version`, `build.repositoryUri`), its settings (environment or size,
instances, capacity, autoscaling, services, volumes, environment variable NAMES; values stay
on the app), `deployedBy`/`deployedByName`, `deployedAt`, `message` (the note its deploy or
rollback was given, when one was); `isCurrent` marks the one running.
Rolling back deploys a version's image and settings again as a NEW current version
(`rolledBackFrom`), with no downtime; its settings are checked as an edit is, and what it
changes is recorded in the app's activity. Confirm with the user before rolling back; the
version running now answers 409.

An update that failed and was rolled back automatically (`rollout.status` `failed` with
`rolledBackTo`) is in the history the same way: the failed version carries `failed`
(`reason`, the same as `rollout.reason`, and `at`), and the current version is the rollback
to `rolledBackTo` (`rollout` `rollback`, `rolledBackFrom`), deployed by the platform
(`deployedBy` `"platform"`) with `rollbackReason`; the app's `build` is that version's again.

```bash
curl -s "${auth[@]}" "$BASE/apps/$APP_ID/versions" \
  | jq '.data[] | {_id, versionNumber, image: .build.version, isCurrent, deployedByName, message}'
curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' "$BASE/apps/$APP_ID/versions/$VERSION_ID/deploy" \
  -d '{"message": "v4 broke the checkout total"}' | jq '.data.versionNumber'
```

Lifecycle: `GET /apps` · `GET /apps/stats` · `GET/PATCH /apps/:id` · `PUT /apps/:id/env` ·
`GET/PATCH /apps/:id/permissions` + `…/permissions/members` · `POST /apps/:id/start|stop|restart` ·
`GET /apps/:id/logs` · `GET /apps/:id/log-stream` · `GET /apps/:id/pod` · `GET /apps/:id/metrics` · `GET /apps/:id/time-series` · `DELETE /apps/:id`.

`GET /apps/:id/pod` (`apps:read`) says what runs the app now: `phase`, `restartCount`, each container's `lastTerminated` `reason` (such as `OOMKilled`, out of memory) and `pendingReasons` (no machine has room, an image or mount problem). `404` when it has no worker (stopped, scaled to zero). Read it when an app is stuck starting or restarts.

To watch a log live, follow `GET /apps/:id/log-stream` (agents: `/agents/:id/log-stream`, runs:
`/workflows/-/executions/:id/log-stream`): Server-Sent Events, each line once with an `id`; on a
drop reconnect with `Last-Event-ID: <last id>` and nothing is missed or repeated. Events `log`,
`pod`, `gap` (lines no longer kept); `end` with `reason` `finished` (stop),
`access-ended` (stop), `credential-expired` (sign in again, reconnect) or `unavailable`
(reconnect). `lines` (default 100; `0` only new), `since`, `container`. In Python:
`for e in client.apps.follow_logs(app_id): print(e.message)` reconnects for you.

Every log read and stream (apps, agents, runs) takes two filters the platform applies:
`since`, an RFC 3339 time or a duration back from now (`10m`, `1h30m`, `2d`), and `q`, the
lines holding a text in any case (plain text, not a pattern; at most 500 characters; a run's
line matches in its message or metadata). With `q`, the count (`lines`, or a page's `limit`
and `total`) is of the matching lines. A stream applies `q` on every connection: send it again
when reconnecting. A value it cannot read is `400`.

App, add-on, build and agent logs are cursor pages: `limit` (default 50, max 200) lines from
the newest, oldest first within the page, with `meta.total` and `meta.nextCursor`; pass it as
`cursor` (same filters, or none) for the lines before, until it is null at the first line. A
cursor of a log that has since restarted or been replaced is `409`: read again without one.

```bash
curl -s "${auth[@]}" "$BASE/apps/$APP_ID/logs?since=10m&q=error&limit=200" | jq -r '.data[].message, .meta.nextCursor'
```

An environment variable's name (create, `PATCH`, `PUT …/env`, a marketplace deploy) is letters,
digits, `_`, `-` or `.`, not starting with a digit; any other (`QA=BAD`, `1ST`)
is refused with `400 validation-error` naming it, and nothing changes on the app.

`GET /apps/:id/time-series?window=24h|7d|30d` is the app's CPU and memory over time from
hourly records (the mean used, the busiest hour, its size; null where it did not
run), for its owner, collaborators and admins; `GET /apps/:id/metrics` measures it now.

`GET /apps/stats` counts the apps `GET /apps` lists, with the same filters (`q`, `status`,
`environmentId`, `publicAccess`), over every one you may see: `{ total, byStatus[{status, total}],
instances }` (replicas set, added up), most first.

Who can open an app is ONE place in the dashboard: the app's **Permissions** tab
(sections Access, Users, Sign-in, Native apps, Connected apps (MCP), Domains).
Access is the platform's Access Control (`PATCH /apps/:id/permissions`
`visibility` public = "Allow all users": every signed-in user) plus how app users
get in: Private, Sign-in required (branded sign-in, below) or Public (below).
Users is one list of everyone who can open it by name, `GET /apps/:id/users`
(`type` platform = a Strongly user, app = an app user; `access` owner, editor =
Can edit, user = Can use). It names other people, so only those who manage the
app read it (owner, Can edit, app admins, administrators); anyone who only uses
it (Can use, an app user, a Home App user) gets 403. Add a Strongly user with `POST
/apps/:id/permissions/members` (`role` editor or user); add an app user as their
Home App with `POST /apps/:id/users`, or to use only with role user. A Home App
is an app user's ONLY app: binding one removes them from every other app
(`removedFromApps` in the answer), and sharing another app with an app user
whose Home App is set (signed up, invited or bound) is refused `400`; they are
never offered by other apps. App users without a Home App can be given any app
you may share with them.

### Branded sign-in, the app's own users, and usage

An app can have its own public sign-in, sign-up, forgot-password and sign-out
pages at `<platform>/app/<slug>/`, with its logo and name, for a customer's or a
team's own users. Anyone who signs up there becomes an **app user** whose home
app is this app (they land in it full screen, never in the platform) and is
listed in the app's permissions. Depending on your Strongly installation they
either get their OWN organization, with their clone of the app's base in it, or
join the APP's organization with their clone there (binding an existing user
then requires them to be an active member of the app's organization). Either
way the app's admins list and manage them (`GET /apps/:id/users?type=app`) and their
clone uses the owner's models, tool workflows, workspace and MCP servers.

How people join (set with `PATCH /apps/:id/auth`). Sign-up is OFF by default: a newly enabled
sign-in page is invitation only until `signupEnabled: true` is sent, and an address that is not
already a user of the app cannot register. Turn sign-up on only when the user asks for public sign-up.

| Mode | Settings | Who gets in |
|---|---|---|
| Open | `signupEnabled: true`, `access: "instant"` | anyone who signs up, once their email is confirmed |
| Approval | `signupEnabled: true`, `access: "approval"` | anyone who signs up, after an app admin approves them |
| Allowed domains | `allowedDomains: ["example.com"]` (with either mode) | only those email domains, for sign-ups and invitations |
| Invitation only (the default) | `signupEnabled: false` | only people an app admin invites |

**MFA for the app's users.** An app user who turns MFA on (their Account, MFA:
an authenticator app or an emailed code) is asked for the code on the app's own
sign-in page after the password; the emails and the authenticator entry carry
the app's name and logo, never Strongly's. `"mfaRequired": true` makes it
required of every user of the app (off by default): one without MFA sets it up
right after signing in (`/account/mfa?required=1`), and the app is not served to
them until they have (the proxy answers a "Set up MFA" page, 403 JSON
`{ "error": "MFA required", "setupUrl" }` to a non-HTML request). The app's owner,
collaborators and admins follow the platform's own MFA policy instead.

**App admins.** An app admin is a user whose role in the app is `admin` (the
`appRole` claim in `X-Strongly-User-Token`). The app's owner is `appRole: "owner"`
(never `admin`). Make someone an app admin on the Permissions tab
(Users, role selector), with `PATCH /apps/:id/users/:id {"role":"admin"}`, or by
inviting them with `"role": "admin"`. The owner and app admins (on some
installations also the admins of the app's organization) may invite,
resend, revoke, approve waiting users, change roles, add existing users and
reset passwords. The app reads `appRole` `"owner"` or `"admin"` for its own admin
features; never an `ADMIN_EMAILS` env var.

**Invitations.** An invitation emails the person the app's name and logo and a
link to the app's branded page `<platform>/app/<slug>/invitation/<token>`, where
they choose a password and are signed straight into the app: Home App = this
app, `appRole` = the invitation's role, active at once, email confirmed. It
works with sign-up off, needs the branded sign-in pages on, follows
`allowedDomains` (403 `domain-not-allowed`), takes a seat like any app user and
expires after 7 days. 409 when an account with that email already exists (add
an existing app user with `POST /apps/:id/users {userId}`) or an invitation to
it is pending.

```bash
# Turn it on (only the fields sent change; enabling also enables Home App).
# Every new account confirms its email with a 6-digit code first. access:
# "instant" (usable once confirmed) or "approval" (then an app admin activates it).
# signupEnabled is false unless sent: leave it out for an invitation-only app.
curl -s -X PATCH "${auth[@]}" -H 'Content-Type: application/json' "$BASE/apps/$APP_ID/auth" -d '{
  "enabled": true, "slug": "client-portal", "signupEnabled": true,
  "access": "approval", "allowedDomains": ["example.com"] }'
# -> data.auth.pages = { signIn, signUp, forgotPassword, signOut }; share signIn.
# GET /apps/:id returns the same under data.auth. The logo is never returned: hasLogo says
# whether one is set, logoSha256 is the SHA-256 (hex) of the stored logo data URL (absent
# without a logo): compare it with the logo you hold before sending it again.
# The pages' look: primaryColor (buttons and links), buttonTextColor, backgroundColor
# (#RRGGBB; null = the platform's own) and headingFont (a Google Fonts family). The
# button text on the button and the links on the background must meet WCAG AA (4.5:1)
# or the PATCH is refused (400, the detail names the pair to change).
curl -s -X PATCH "${auth[@]}" -H 'Content-Type: application/json' "$BASE/apps/$APP_ID/auth" -d '{
  "primaryColor": "#0F2340", "buttonTextColor": "#C9A227", "backgroundColor": "#F7F8FA",
  "headingFont": "Cormorant Garamond" }'

# Everyone who can open it by name (type platform | app, access owner | editor | user);
# status active | pending (waiting for approval) | archived (owner, app admins, admins only)
curl -s "${auth[@]}" "$BASE/apps/$APP_ID/users?type=app&status=pending&q=&sort=-createdAt&limit=50"
curl -s "${auth[@]}" "$BASE/apps/$APP_ID/users/$USER_ID"                       # one user; PATCH and reset-password answer it too
curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' -d "{\"userId\": \"$USER_ID\"}" \
  "$BASE/apps/$APP_ID/users"                                                  # add an app user (POST /users role app): Home App (their only app: other apps removed) + their agent clone; 400 if another app's
curl -s -X PATCH "${auth[@]}" -H 'Content-Type: application/json' -d '{"active":true}' \
  "$BASE/apps/$APP_ID/users/$USER_ID"                                         # approve / re-enable
curl -s -X PATCH "${auth[@]}" -H 'Content-Type: application/json' -d '{"active":false}' \
  "$BASE/apps/$APP_ID/users/$USER_ID"                                         # signed out, cannot sign in
curl -s -X PATCH "${auth[@]}" -H 'Content-Type: application/json' -d '{"role":"admin"}' \
  "$BASE/apps/$APP_ID/users/$USER_ID"                                         # their role in the app (appRole): admin | user; the app's admins only
curl -s -X POST "${auth[@]}" "$BASE/apps/$APP_ID/users/$USER_ID/reset-password" # emails a reset code (Home App users)
curl -s -X DELETE "${auth[@]}" "$BASE/apps/$APP_ID/users/$USER_ID"                   # off the app; account kept

# Invitations (the app's admins only; branded sign-in pages on)
curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' "$BASE/apps/$APP_ID/users/invitations" \
  -d '{ "email": "pat@example.com", "name": "Pat Lee", "role": "user" }'   # 201; role admin | user (default user)
# optional: "returnPath": "/invitations/123?token=abc" (where in the app they land once they have chosen a password: a path inside the app
#   starting with one "/", never a full URL or another host, 400 otherwise; default the app's start page) and
#   "invitedByName": "Dana Lee" (who the email says invited them, plain text <= 100; default the calling account's name). A resend keeps both.
# -> { id, appId, email, name, role, status: "pending", expiresAt, invitedBy, invitedByName, returnPath, createdAt, acceptedAt: null }
curl -s "${auth[@]}" "$BASE/apps/$APP_ID/users/invitations?status=pending&limit=50"  # status pending | accepted | revoked | expired (omitted = all); next page: &cursor=<nextCursor>
curl -s -X POST "${auth[@]}" "$BASE/apps/$APP_ID/users/invitations/$INVITATION_ID/resend"  # new link, fresh 7 days; the old link stops working
curl -s -X DELETE "${auth[@]}" "$BASE/apps/$APP_ID/users/invitations/$INVITATION_ID"       # 204, revoked; its link stops working

# Usage (the platform's own count of proxied requests; range 7d | 30d | 90d)
curl -s "${auth[@]}" "$BASE/apps/$APP_ID/analytics?range=30d"          # summary, per day, session lengths, starts by weekday/hour, traffic (requests by status class, serverErrorRate, latencyP50Ms/P95Ms per day)
curl -s "${auth[@]}" "$BASE/apps/$APP_ID/analytics/users?range=30d&sort=-minutes&limit=50"  # who used it: sessions, minutes, requests, lastSeen
curl -s "${auth[@]}" "$BASE/apps/$APP_ID?include=analytics&range=30d"  # detail with the summary
```

### The app's own mail (SMTP server and sender)

Every email the platform sends for an app (sign-up and sign-in codes, password resets, the
notice to an address that already has an account, invitations, paid-access team invites) leaves
from the platform's own address. Give the app mail settings and ALL of them go through the app's
own SMTP server from its own address instead; remove them and they go back. No Reply-To is
added. The connection is always TLS: `starttls` (upgraded, a server without TLS is refused,
usually port 587) or `tls` (implicit, usually port 465), the certificate verified. The password
is write-only: stored encrypted, never returned (`passwordSet` says whether one is stored), never
in an error. Only the app's owner, its app admins and administrators read or change it (the
people who configure its sign-in). Ask the user for the SMTP details: never invent them.

```bash
# First save: every field but fromName (the name shown; absent = the app's name).
curl -s -X PATCH "${auth[@]}" -H 'Content-Type: application/json' "$BASE/apps/$APP_ID/mail" -d '{
  "smtpHost": "smtp.example.com", "smtpPort": 587, "security": "starttls",
  "username": "mailer@example.com", "password": "<smtp password>",
  "fromAddress": "hello@example.com", "fromName": "Field Notes" }'
# -> data = { appId, mail: { appId, smtpHost, smtpPort, security, username, passwordSet: true,
#             fromAddress, fromName, updatedAt, updatedBy } }
# Later PATCHes send only what changes (a password replaces the stored one; left out keeps it;
# "fromName": null removes the name). A bad field is 400 with errors: [{ field, message }].
curl -s "${auth[@]}" "$BASE/apps/$APP_ID/mail"                     # data.mail: the settings, or null (platform address)
curl -s -X POST "${auth[@]}" "$BASE/apps/$APP_ID/mail/test"         # one email to YOUR address through the saved settings
# -> { appId, delivered: true, to, from, response } or { ..., delivered: false, error: "<SMTP error>" }
curl -s -X DELETE "${auth[@]}" "$BASE/apps/$APP_ID/mail"            # 204: back to the platform's address
```

STAN / agent tools: `get_app_mail`, `update_app_mail`, `delete_app_mail`, `send_app_test_email`.
Python SDK: `client.apps.mail`, `update_mail`, `delete_mail`, `send_test_email`.

### Charging for access (the owner's own Stripe account)

**Needs the Stripe App Payments plugin.** Paid access exists only while the Stripe App Payments marketplace plugin is installed and on for the organization (`POST /plugins/instances` with `pluginId` `stripe-app-payments`, by someone your organization allows to manage plugins). Without it every paid-access endpoint answers `409 plugin-not-installed` and the app's Permissions tab shows no Paid access card. The plugin refuses to be turned off or uninstalled while any app still charges (`409 invalid-state`).

An app with branded sign-in can sell access with the owner's OWN Stripe keys
(no platform fee; nothing goes through Strongly). This is NOT Strongly billing:
it is unrelated to the Strongly subscription, credits or FinOps, and nothing
here touches them. Plans are recurring Stripe
prices; a plan is `individual` (one person pays for themself) or `team` (one
payer pays per seat and invites members, who pay nothing).

```bash
# Keys (stored encrypted, never readable back) and settings; the owner registers
# data.paidAccess.webhookUrl in their Stripe dashboard and pastes its signing secret.
curl -s -X PUT "${auth[@]}" -H 'Content-Type: application/json' "$BASE/apps/$APP_ID/paid-access" -d '{
  "stripeSecretKey": "sk_live_...", "stripeWebhookSecret": "whsec_...", "graceDays": 3 }'
curl -s -X PUT "${auth[@]}" -H 'Content-Type: application/json' "$BASE/apps/$APP_ID/paid-access/plans/pro" \
  -d '{ "name": "Pro", "kind": "individual", "stripePriceId": "price_...", "trialDays": 14 }'
curl -s -X PUT "${auth[@]}" -H 'Content-Type: application/json' "$BASE/apps/$APP_ID/paid-access/plans/team" \
  -d '{ "name": "Team", "kind": "team", "stripePriceId": "price_...", "minSeats": 2 }'
curl -s -X PUT "${auth[@]}" -H 'Content-Type: application/json' "$BASE/apps/$APP_ID/paid-access" -d '{ "enabled": true }'
curl -s "${auth[@]}" "$BASE/apps/$APP_ID/paid-access"                         # settings (key masked) and plans
curl -s "${auth[@]}" "$BASE/apps/$APP_ID/paid-access/subscriptions?status=active"  # payer, plan, status, seats
```

Users of the app pick a plan at `<platform>/app/<slug>/plans` (Stripe Checkout)
and manage it at `<platform>/app/<slug>/billing` (Stripe Customer Portal; a team
payer also runs seats, members and invites there). The proxy serves a user
while a subscription covers them; those who manage the app (the owner, Can edit
collaborators, app admins and, on some installations, the organization's
admins) never need one. Plans are for the app's users (app users, Can use,
Home App users). Inside the app, link to `_strongly/billing`
and `_strongly/plans` (`target="_top"`). A covered user's token carries
`user.plan` `{ id, kind, status }`: gate features on it, never on anything
the client sends.

### Native app sign-in (the developer's own iPhone app)

A developer can ship their own iPhone app for the app's users, with native
sign-in screens (no web pages). Its users are app users only, bound to the app
as their Home App, by the same rules as the branded pages (sign-up open or
closed, instant or approval access, allowed domains, the agent cloned for each
user). Only the settings are REST; the sign-in itself is done by the
`StronglyAppAuth` Swift package, never by REST calls of your own.

```bash
# Turn it on (needs the branded sign-in settings saved; enables Home App).
curl -s -X PATCH "${auth[@]}" -H 'Content-Type: application/json' "$BASE/apps/$APP_ID/native-sign-in" \
  -d '{ "enabled": true, "iosBundleIds": ["com.example.portal"] }'
curl -s "${auth[@]}" "$BASE/apps/$APP_ID/native-sign-in"   # { appId, nativeSignIn: { enabled, iosBundleIds, updatedAt, updatedBy } }
```

The iPhone app uses the `StronglyAppAuth` Swift package (iOS 17+) with the
Server URL and App ID shown in the Native apps section of the app's Permissions tab. The
package covers the whole flow for that app: reading the app's sign-in settings,
sign-up (emails a 6-digit code), email verification, sending a code again
(verify email or reset password), password reset, opening an invitation link
(its email, name and role) and accepting it (then signing in), email and
password sign-in, listing and ending the user's sessions, signing out
everywhere, and deleting the account (password confirmed; required by the App
Store). Sign-in refuses a Strongly platform account (`not-an-app-user`),
another app's user (`other-app-user`), an unconfirmed email
(`email-not-verified`) and a user still waiting for approval
(`account-inactive`). The session belongs to that install of the iPhone app:
signing in never signs out the Strongly app, another install or a browser, and
signing in again on the install replaces only its earlier session; it is exempt
from the browser 60-minute idle timeout and 5-session limit, and signs out after
30 days without use (renewed on each use), on sign-out, a password reset, or
when the user is deactivated or archived. Codes are single-use, last 10 minutes,
take 5 guesses; wrong passwords and codes lock the address out of the app for 15
minutes. Signed in, the package's `openApp()` opens the app (with an apps domain,
at the app's address) signed in as that user; the app gets the user as from the
web, `X-Strongly-User-Token`. Direct REST calls with the user's sign-in reach
only `GET /me` and `DELETE /me` (every other route 403 `app-user-restricted`;
call the app's own API through the proxy instead).
Chat with the user's agent from the phone as a stream, never a plain request:
the app relays the platform's run SSE (`POST /agents/:agentId/threads/:id/runs`
with `Accept: text/event-stream`) unchanged and the phone reads it with
`AppProxySession.events(path, body:)`. A user's on-demand clone does NOT wake
by itself when they sign in or open the app. To have it ready, the app calls
`POST /agents/:id/wake` for the user; otherwise their first message after a sleep wakes it:
`thread.run.waiting_for_pod` arrives at once (show "starting up"), then
`pod_ready`, `message.delta`, `completed`. No request timeout applies: a slow
cold start (minutes after a release or on a new node) still answers, and the run
fails only when the agent can never start, with an error naming why.
Face ID sign-in: after an email sign-in, `enableBiometricSignIn(reason:)` asks
once and keeps the session only in the Keychain under `.biometryCurrentSet`
(`WhenPasscodeSetThisDeviceOnly`, never synced, unreadable once enrolment
changes); at launch `signInWithBiometrics(reason:)` reads it after Face ID and
resumes the session; `disableBiometricSignIn()` turns it off; sign
out and account deletion remove it. `BiometricSignInError` names the case
(`cancelled`, `failed`, `lockedOut`, `invalidated`, `sessionEnded`, ...); the
app then shows its email sign-in. The app needs `NSFaceIDUsageDescription`.

### Remote MCP for the app's users (Claude, ChatGPT)

An app can offer its own MCP server to its users' AI clients: each user adds
the server URL to Claude (Settings, Connectors, Add custom connector) or
ChatGPT (connectors), signs in on the app's branded page, approves the client
on a consent page that lists the scopes, and the client then sees only that
user's data. The platform runs the OAuth 2.1 server (PKCE S256, DCR and Client
ID Metadata Documents, rotating refresh tokens) and checks every request at
`<platform>/mcp/apps/<appId>` before forwarding it to the app's MCP path.
Needs branded sign-in; only the owner changes it.

```bash
curl -s -X PATCH "${auth[@]}" -H 'Content-Type: application/json' "$BASE/apps/$APP_ID/remote-mcp" \
  -d '{ "enabled": true, "path": "/mcp",
        "scopes": [{ "name": "records:read", "description": "Read your records" }],
        "redirectHosts": ["claude.ai", "chatgpt.com"], "loopbackRedirects": false }'
curl -s "${auth[@]}" "$BASE/apps/$APP_ID/remote-mcp"        # { appId, remoteMcp, serverUrl, issuer, jwksUrl }
curl -s "${auth[@]}" "$BASE/apps/$APP_ID/mcp-connections"   # every user's connections (paged)
curl -s -X DELETE "${auth[@]}" "$BASE/apps/$APP_ID/mcp-connections/$CONNECTION_ID"   # disconnect at once
```

The app's MCP endpoint (Streamable HTTP; stateless JSON mode of the official
SDKs works) receives only checked requests, with the user as
`X-Strongly-User-Token` and the access token as `X-Strongly-Mcp-Token`: an
ES256 JWT (`typ at+jwt`; `iss` = `<platform>/oauth/apps/<appId>`, `aud` =
the server URL, `sub` = user id, `client_id`, `scope`). Verify it with
`<platform>/oauth/jwks` (the app gets the issuer and audience as
`STRONGLY_MCP_ISSUER` and `STRONGLY_MCP_SERVER_URL`),
enforce the scopes in every tool, read only `sub`'s data, never take a user id
as a tool argument. The app shows a user their own connections with
`GET /me/mcp-connections` and `DELETE /me/mcp-connections/:id` (called with the
user's token, only that app's; an API key needs `credentials:read` /
`credentials:write`). Turning it off disconnects everyone; every
authorization, token, refresh, revocation and tool call is audited.

**Sign-out inside a home app.** A home app fills the screen with no platform
chrome, so the app links its own sign-out: `<a href="_strongly/sign-out"
target="_top">Sign out</a>` (relative to the app's root; `target="_top"` so the
whole page navigates, not the frame). It ends the session, clears the cookie and
lands on the app's branded sign-in page. From script: `POST` the same address,
then set `window.top.location.href` to the `redirect` it answers. The page
`auth.pages.signOut` does the same from a plain link.

---

### Public apps (anyone on the internet, no sign-in)

A public app (a marketing site with a waitlist form) is served to anyone without
signing in on the platform's apps domain, never the dashboard's origin, at the
root of its own host: `https://<slug>.<apps domain>/` (`url` from the GET; never
build it). `slug` is the app's one slug, shared with branded sign-in: an app is
public OR signs people in. It is an ordinary website, paths unchanged: its own cookies (made host-only), `localStorage` and service
workers work. A caller with a credential is served as anyone. A platform
without an apps domain answers `404 public-apps-disabled`.

Requests carry NO identity (no `X-Strongly-User-Token`); while it is a public
site the app has NO Strongly API access (the API refuses its token) and it
uses only its granted add-ons, data sources and models: a waitlist form writes
to the app's own database add-on from the app's server route. Only the owner or
an admin may turn it on, and only after the user acknowledges the risk
(`riskAcknowledged: true`): quote `risk` from the GET and wait for their yes.

```bash
curl -s "${auth[@]}" "$BASE/apps/$APP_ID/public-access"     # status off|preparing|live, slug, url, host, pathUrls, risk, conflicts
curl -s -X PATCH "${auth[@]}" -H 'Content-Type: application/json' "$BASE/apps/$APP_ID/public-access" \
  -d '{ "enabled": true, "riskAcknowledged": true, "slug": "my-site" }'
# poll until "status": "live" (the app restarts once without platform access)
curl -s -X PATCH "${auth[@]}" -H 'Content-Type: application/json' "$BASE/apps/$APP_ID/public-access" -d '{ "enabled": false }'
```

- A whole-app site can not have branded/native sign-in, Home App, paid access,
  workflows, feature stores or agents. A product with a signed-in area is TWO
  apps: the public site, and a branded sign-in app it links to.
- `paths: ["/oauth", "/webhooks"]` makes only those prefixes of a signed-in app
  public, at `https://<slug>.<apps domain>/<path>` (`pathUrls`): OAuth
  callbacks, webhooks, an MCP server. The caller's own `Authorization` reaches
  the app; Strongly credentials are refused. Register `pathUrls` with the other
  service; never a dashboard address.
- Edge: its own load balancer with per-IP rate limits (anonymous form posts
  tighter: 429), body limit `maxRequestBytes` (413), HTTPS only.

#### Custom domains (the owner's own domain, certificate automatic or uploaded)

Any app on a platform with an apps domain, public or signed-in (a signed-in app
signs its users in through Strongly there too).

```bash
curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' "$BASE/apps/$APP_ID/domains" -d '{ "hostname": "www.example.com" }'
# answers dnsRecords: tell the user to set them exactly:
#   routing:     CNAME www.example.com -> <slug>.<apps domain>   (apex: true = root domain: ALIAS/ANAME/flattened CNAME)
#   ownership:   TXT _strongly-verify.www.example.com "strongly-verify=<token>"  (required for a root domain or a provider that hides the CNAME)
#   certificate: CNAME _<hash>.www.example.com -> _<hash>.acm-validations.aws  (automatic certificate; keep it, it renews with it)
curl -s "${auth[@]}" "$BASE/apps/$APP_ID/domains"                       # status pending|active|failed, dns, certificate, lastCheckError
curl -s -X POST "${auth[@]}" "$BASE/apps/$APP_ID/domains/$DOMAIN_ID/refresh"   # check now (a failed certificate is requested again)
curl -s -X DELETE "${auth[@]}" "$BASE/apps/$APP_ID/domains/$DOMAIN_ID"
```

- Served (`active`) once DNS shows the hostname is this app's (its CNAME names
  the app's address, or its TXT ownership record carries its token: reaching the
  shared load balancer alone is `dns.status: unverified`) and the certificate is issued: usually minutes (DNS up to 48 hours). The platform
  checks every minute until then, hourly after.
- `lastCheckError` names the problem: a CNAME pointing elsewhere, a record not
  in DNS yet, CAA records that do not allow `amazon.com`, a missing validation
  record (renewal would fail).
- Own certificate: `POST /apps/:id/certificates` `{certificate, privateKey, chain,
  domainIds}` (PEM; checked: key matches, chain reaches a trusted root, valid now,
  covers each domain; the key goes to AWS Certificate Manager only).
  `PUT /apps/:appId/certificates/:id` replaces it in place (renewal, no gap);
  `PATCH /apps/:appId/domains/:id {"certificate": {"source": "issued"}}` or
  `{"source": "uploaded", "certificateId"}` switches. Never ask a user to paste
  a private key into a chat: they upload it in the Domains section or by API.

## 3. Identity

The proxy signs the user in and passes identity as a **signed JWT**, the app
reads it, never builds a login screen. It arrives one of two ways, both the same
token:

- **`X-Strongly-User-Token`**, set by the proxy for end-user browser requests.
- **`Authorization: Bearer <jwt>`**, set for server-to-server / agent calls
  (e.g. a Strongly agent acting in your app as its owning user).

Read either and decode it. An app holds no signing secret and needs none: the
proxy is the trust boundary, only the platform reaches the app. Identity is under
`claims.user` (or `claims.owner`):

```js
// auth.js (from kanban)
import jwt from 'jsonwebtoken';
const readClaims = (t) => (t ? jwt.decode(t) : null);   // null when it is not a token
const extractToken = (req) => req.headers['x-strongly-user-token']
  || (req.headers.authorization?.match(/^Bearer\s+(.+)/i)?.[1]) || null;

app.use('/api', (req, _res, next) => {
  const c = readClaims(extractToken(req));
  req.user = c?.user || c?.owner || null;   // NO invented user; null when absent
  next();
});
```

Convenience headers also exist (`X-Strongly-User-Id/Email/Name/Roles`,
`X-Strongly-Org-Id`); the JWT is canonical. The user claim carries two roles,
never interchangeable: **`appRole`**, the user's role IN THIS APP (`owner` for
the app's owner, never `admin`; `admin` for a user given the admin role in the app;
otherwise exactly the role granted: `user`,
`viewer`): gate the app's features on it, and its admin features on `appRole`
`"owner"` or `"admin"` (never an
`ADMIN_EMAILS` env var); and **`role`**, their
PLATFORM role (`admin`, `developer`, `app`), which only the platform reads. An
app admin who signed up through the branded page is `role: "app"`,
`appRole: "admin"`. Never use `role` for the app's own permissions.

---

### An agent for each user (per-user-agent apps)

Build the agent once as a normal agent (the BASE, an agent the app's OWNER
owns). The app makes each user's own **clone** of it itself, when the user first
needs it (the platform makes none on sign-up or binding): owned by the user,
recording the app (`appId`) and its base (`baseAgentId`). Clones and their rules
are the agents reference's "Agent clones"; what is app-specific:

The app's **backend** calls `$STRONGLY_API_URL/api/v1` forwarding the request's
`X-Strongly-User-Token` **unchanged** (never decoded and re-signed, never
stored: it expires in an hour). The platform adds the app owner's credentials
to the call; on the user's areas (`/agents`, `/primitives`, `/library`) the call acts
as the signed-in user, through the app:

- `POST /agents/:id/clone` (the base: one of the app owner's own agents, or one
  shared with the user to clone) with body `{ timezone }` (optional: the user's
  IANA time zone, e.g. `"America/Chicago"`; left out, the base agent's zone, UTC
  when the base has none) makes the user's clone when they
  have none (409 names an existing one). The clone's `timezone` is the one field
  the app may change on it (`PATCH /agents/:id { timezone }`, e.g. when the user
  moves); its open recurring tasks are re-timed to the new zone. `POST /agents` with Agent Builder input
  makes an agent of the app's own design for the user instead.
- `GET /agents` lists only that user's agents of this app; another user's agent
  answers 404. Then `POST /agents/:id/start`, `POST /agents/:id/wake` (have a
  sleeping one ready), `POST /agents/:id/threads`,
  `POST /agents/:agentId/threads/:id/runs` (SSE), `DELETE /agents/:id`.
- `POST /library/knowledge-bases` + `.../:id/documents` make and fill the user's
  own knowledge base, private to their clone.
- An app's clone uses the models, tool workflows, workspace and MCP servers an
  app user cannot hold as the app's OWNER; the base's data sources and add-ons
  as its user. It may do what the base's allowlist grants, NEVER adding data
  sources or add-ons. The app's own request for the user (no clone calling) and
  an agent of the app's own design are granted no feature. Gateway calls record user + clone + app.
- App users reach their agents ONLY this way, through their Home App; the
  dashboard stays closed to them. With their own sign-in an app user sees only
  their app cards (name and icon), opens an app full screen, and changes their
  own password and MFA; everything else (every other REST route included) answers
  them 403 `app-user-restricted`. Developers and admins through an app are held
  to the same rule.
- Deleted with its tasks and per-user layer when the app deletes it, the user
  is removed/unbound from the app or archived, or the app is deleted (the base
  stays).
- A user token that does not verify is refused (401 with why), never run as
  the owner. A user token alone (no bearer) is not a credential.

Python SDK: `client.for_user(token).agents.clone(base_agent_id)`, `client.agents.clones(id)`,
`client.agents.sync(id)`, `client.agents.set_allowed_features(id, [...])`.
User guide: Agent Clones (agents/agent-clones).

## 4. Wiring: `STRONGLY_SERVICES`

**Volumes are not services:** an app reads a volume's files directly. Pass
`volumes: ["<volume id>", ...]` on create (`POST /apps`) or update (`PATCH /apps/:id`:
a running app rolls out with them at once); each must be one the app's owner may
use (their own, or shared with them) and shared: a project's volume only once it is
changed to shared (`references/compute.md` section 5), and never two of one name. Each
mounts at `/volumes/shared/<name>`. `code/` is read-only (absent for a
volume created as shared, which holds data only), `data/` at its latest
data, read and write (read-only where the owner may only read the volume: a write
fails with `Read-only file system`), every written file saved to the volume as a new version as
the app goes (no Sync). The app needs a disk size (its volumes are kept on it).
This is how sample data in a volume's `data/` reaches a deployed app.

Everything you connect (addons, data sources, AI models, workflows) arrives as one
JSON env var. Read connections from it, never hardcode a host or key. The shape is
a category tree under a top-level **`services`** object; addons and data sources
are keyed **by type**, each holding an **array** (you can connect more than one of
a type), and each entry carries its connection under `.connection` and any secrets
under `.auth.credentials`:

```js
const s = (JSON.parse(process.env.STRONGLY_SERVICES || '{}')).services || {};

// ADDON (a managed store you provisioned), e.g. postgres. addons.<type> is an
// array: take [0], or match on configId when a type has more than one.
const pg   = s.addons?.postgres?.[0];               // or ?.find(a => a.configId === 'orders-db')
const conn = pg?.connection?.connection_string;     // also pg.connection.uri; host/port/database on .connection
const user = pg?.auth?.credentials?.username;       // password in pg.auth.credentials.password
// pg.internal === true => the app's OWN metadata store; hide it from any user "pick a database" list.

// DATA SOURCE (an external connection), same type-keyed shape, e.g. s3:
const s3     = s.datasources?.s3?.[0];
const bucket = s3?.connection?.bucket;              // fields vary by type; see references/datasources.md
const akid   = s3?.auth?.credentials?.access_key_id;

// AI MODEL via the AI GATEWAY. Not a top-level array: one gateway holding the
// models you connected. Call the gateway (OpenAI-compatible) at its base_url.
const gw    = s.aigateway;
const model = gw?.available_models?.[0];            // { _id, vendor_model_id, provider, modelType, display_name, purposes, ... }
// purposes: what the user picked the model for when deploying a marketplace offering
// that declares deploy.json ai_models (e.g. ["tts"]); [] for a model picked without one.
const ttsModels = (gw?.available_models ?? []).filter((m) => m.purposes.includes('tts'));
// POST `${gw.base_url}/...` with model: model._id (a vendor name can belong to several models); see references/ai-gateway.md.

// ML MODEL from the model registry (mlModels). Its endpoint is the complete address: add nothing, send no key.
const ml = s.mlmodels?.find((m) => m.name === 'churn');  // { id, name, endpoint, framework, problem_type, version, ... }
// POST ml.endpoint { "input_data": { tenure: 12, plan: "pro" } }   (one row, or a list of rows)
//   -> { prediction, predictions: [..], probabilities?: [[..]], latency_ms }

// WORKFLOWS you connected:
const wf = s.workflows?.available_workflows?.[0];   // POST its input to wf.endpoints.proxy_url (no auth header of your own)
// A direct trigger call carries your app's identity: the pod's auth proxy signs it with the app owner's
// token (a workflow of your own namespace only). A workflow deployed since this was added takes the call
// only when that owner may use it, else answers 403 with the reason.
```

- Everything hangs off `STRONGLY_SERVICES.services`. Addons and data sources are
  `services.<addons|datasources>.<type>[]`; the AI gateway is `services.aigateway`
  (`available_models` + `providers` + `base_url`); ML models are `services.mlmodels[]`;
  workflows are `services.workflows`.
- Match a specific store on **`configId`** (stable, = the manifest addon `id`), not
  the dynamic `id` (`mongodb-abc123`), when a type has more than one.
- Respect **`internal: true`** addons (the app's own store), hide them from any
  user-facing "pick a database" UI.
- Connections live under `service.connection` (`connection_string`/`uri`, `host`,
  `port`, `database`, ...), secrets under `service.auth.credentials`. Degrade
  honestly if a service is absent; don't fabricate one.
- An addon entry for an app bound to a database role carries `role: { id, name,
  preset }` with the role's connection, plus `admin_connection` (the owner) only
  when the binding enables it: serve with `connection.connection_string`, run
  migrations with `admin_connection`. A PostgreSQL entry whose owner turned the
  TLS option on (off by default) has
  `connection.ssl = { mode: "verify-full", root_cert_path:
  "/etc/strongly/addon-ca/ca.crt" }`. See `references/addons.md` section 13.

You choose what's wired at create time by declaring ids in the `addons`,
`dataSources`, `aiModels`, `mlModels`, `workflows` arrays (discover via `GET $BASE/addons`,
`/data-sources`, `/ai-gateway/models`, `/mlops/models`, `/workflows`). How you pass them depends on the route:
- JSON `POST $BASE/apps` and `PATCH $BASE/apps/:id`: send them as top-level body
  fields, e.g. `{"addons":["<id>"]}`. On `PATCH` each array REPLACES the connected set.
- Multipart `POST $BASE/apps/import` (zip bundle): they are NOT standalone form
  fields; put them in the `metadata` JSON string, e.g. `metadata={"addons":["<id>"]}`.

`STRONGLY_SERVICES` is built from the connected set at every rollout. Changing the
set (or the volumes, the environment variables or the autoscaling) with
`PATCH /apps/:id` rolls a running app out at once with no downtime; a stopped app
gets it when it starts. Declaring ids up front, at create or upload, is the
one-shot path. Adding, swapping or removing a service later never needs the app
recreated (the app page does the same on Settings, Services and Volumes, with
the deploy page's pickers). Each service must be one the app's owner and the
caller may use (an add-on running), or the PATCH is refused naming it with
nothing changed. The rollout is a new app version (`GET /apps/:id/versions`)
and is reported as any deploy is: poll `GET /apps/:id/status` until
`rollout.status` is `complete`, or `failed` with why and the version that keeps
serving.

Hugging Face: every app gets its OWNER's Hugging Face token (Profile >
Integrations > Hugging Face) as `HF_TOKEN` and `HUGGING_FACE_HUB_TOKEN`, read at
each deploy, start, restart and environment change (as self-hosted models and
fine-tuning runs get it). Absent when the owner has none; never set it as an app
variable (the names are the platform's). `GET /apps/:id/platform-environment`
lists it with the other platform variables.

**Autoscaling:** `autoscaling` on `POST /apps` or `PATCH /apps/:id` is the whole
block `{ "enabled": true, "minReplicas": 1-20, "maxReplicas": 1-50 (more than
minReplicas), "cpuThreshold": 1-100, "memoryThreshold": 1-100 (percent of the
app's size), "scaleUpCooldown": 30-600, "scaleDownCooldown": 60-900 (seconds) }`;
`"autoscaling": null` turns it off (the app runs `instances`). The platform reads
the CPU and memory use itself: there is no polling interval.

**Scale to zero when idle:** `scaleToZero` on `POST /apps` or `PATCH /apps/:id` is
`{ "enabled": true, "idleMinutes": 1-1440 }` (off by default; `null` turns it off,
and a sleeping app then starts at once). The running app goes to zero instances
(status `idle`, no compute charged) once no request or open WebSocket/SSE
connection has reached it for `idleMinutes`; its next request wakes it. A browser
gets a Starting page that reloads itself; an API, webhook, SSE or WebSocket call
waits until the app is ready, with no deadline, and fails only when the app can
never start (the error names why). An app should not depend on in-memory state
surviving idle periods. A stopped app is never woken. Keep it off for apps called by webhook senders that give up quickly.

---

## 5. Artifacts (the Library API)

An **artifact** is a file the app produces for the user (report, export, PDF/HTML,
document). Store it in the platform Library (encrypted, up to 100 MB)
instead of the app's ephemeral disk, then hand the user a **signed download link**
(`POST /library/artifacts/:id/download`) so the browser downloads it from storage
directly, not streamed back through the app and proxy. The platform issues the link only to a
caller who may read the artifact, records it in the audit log, and the link works
for **5 minutes**, saved as the artifact's title (`attachment`, never cached).
Anyone holding the link can use it until it expires: mint it per request, for the
signed-in user, never cache or share it.

The app calls the platform API for this. **Inside Strongly the bearer is
auto-injected** (see `SKILL.md`), the app doesn't manage a key; it calls
the platform API under `$STRONGLY_API_URL` (for example `GET /api/v1/apps`) and auth is handled. (Outside Strongly, an
`X-API-Key` is used.)

```bash
# Save: POST $BASE/library/artifacts  (artifacts:write)
curl -s -X POST "$STRONGLY_API_URL/api/v1/library/artifacts" -H 'Content-Type: application/json' \
  -d '{"title":"Q3 report","artifact_type":"report","contentType":"application/pdf",
       "encoding":"base64","content":"'"$(base64 -i report.pdf)"'"}'   # -> data._id
# Optional "encrypted":true keeps it private to the owner (fixed; can never be shared or public)

# Serve: POST $BASE/library/artifacts/:id/download  (artifacts:read)
#   -> {url, expiresAt, expiresInSeconds: 300, fileName, sizeBytes}
```

Serving pattern behind the proxy: the app's own endpoint (which knows the user
from §3) issues a download link and **302-redirects** the browser to it, the heavy
bytes go straight from storage to the browser, only a small redirect passes through the app.

```js
app.get('/download/:id', async (req, res) => {
  if (!req.user) return res.status(401).end();
  const r = await fetch(`${process.env.STRONGLY_API_URL}/api/v1/library/artifacts/${req.params.id}/download`,
    { method: 'POST' });                          // bearer auto-injected inside Strongly
  res.redirect(302, (await r.json()).data.url);
});
```

Also: `GET /library/artifacts` (gallery), `/library/artifacts/:id/versions` + `…/versions/:version/restore`,
`PATCH`/`DELETE`, and sharing through `/library/artifacts/:id/permissions` (members and visibility).

---

## 6. The manifest (`strongly.manifest.yaml`)

An app's **`strongly.manifest.yaml`** sits in its root (next to its `Dockerfile`,
or in the `folderPath` you deploy from). Write one: it sets the type, port and
health check explicitly (without one the build guesses the type from the files).
The build refuses a manifest with an invalid field, naming it. `type` is one of
`react`, `nodejs`, `static`, `fullstack`, `flask`, `rshiny`, `mcp_server` or
`custom`; any other value (`app`, for one) fails the build:

```yaml
# strongly.manifest.yaml
version: "1.0"
type: nodejs            # react | nodejs | static | fullstack | flask | rshiny | mcp_server | custom
name: kanban
description: Project board with real-time collaboration

ports:
  - port: 3000          # the port the app listens on; PORT is set to it
    name: http

env:
  - name: NODE_ENV
    value: production

health_check:
  path: /health
  initial_delay: 15
  period: 30
```

| Key | Purpose |
|---|---|
| `version` / `type` / `name` / `description` | Identity; `type` from the list above. |
| `ports[]` | `port`, `name`, `expose`. The app listens on its port (the first with `expose`, else the first) and the platform routes to it; `PORT` is set to the same port, so binding `PORT` or the declared port both work, and a Dockerfile that runs the app on that port needs no change. Ports below 1024 (static's 80) work too. |
| `env[]` | `name`, `value`, `required`, `secret` (stored as a secret), `buildtime` (a build arg), `description`. |
| `runtime` | `command`, `working_dir`, `health_check_path`, `startup_timeout`. |
| `health_check` | `path`, `initial_delay`, `period`, `timeout`, `failure_threshold`: the readiness probe (serve it, §1). |
| `resources` | `cpu_request`, `memory_request`, `cpu_limit`, `memory_limit`, `gpu`. |
| `proxy` | `websocket`. |

What the app is connected to (addons, data sources, AI models, workflows) is set
on the app (§2, §4), not in this file; the running app reads the connections from
`STRONGLY_SERVICES`.

**Marketplace offerings only:** an offering also ships a `deploy.json`, the
deploy **wizard** the marketplace shows (its steps, resource options, and the
addons it provisions, whose `addons[].id` becomes the `configId` you match in
`STRONGLY_SERVICES`). See `references/marketplace.md`. A one-off app never needs
one; `strongly.manifest.yaml` is the file the build reads.

---

## Checklist
- [ ] Vite `base: './'`; client base derived from the URL (no `import.meta.env.BASE_URL`).
- [ ] `strongly.manifest.yaml` in the app root with a `type` the builder accepts.
- [ ] Server: listen on `PORT`, else 3000; base from `STRONGLY_URL` (the platform sets it), read once at startup; static `/assets` before auth; 404 static-looking paths in the SPA fallback; asset paths rewritten to `STRONGLY_URL`; `Cache-Control: no-store` on the shell.
- [ ] `GET /health → 200`.
- [ ] Identity by reading `X-Strongly-User-Token` **or** `Authorization: Bearer` and decoding it; no invented user.
- [ ] Services from `STRONGLY_SERVICES`, matched on `configId`, internal addons hidden.
- [ ] Artifacts saved to the Library; downloads via 302 to a short-lived pre-signed URL.
- [ ] After deploy: build `completed` AND app healthy before declaring success; read build-logs on failure.
- [ ] When unsure about any of this, compare against the **kanban** app.
