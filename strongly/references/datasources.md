# Data Sources

A Strongly **data source** is a connection to an **external** store the user
already runs (a Postgres/MySQL/SQL Server/Oracle database, a Snowflake/BigQuery/
Redshift warehouse, a MotherDuck database or DuckDB/Parquet file in S3 (read only), a Mongo/Elasticsearch/DynamoDB/Firestore/Redis store, or an
S3/MinIO/GCS/Azure object bucket). The user supplies the host and credentials;
the platform stores them encrypted and hands the connection to apps and workflows
by id. Strongly does not provision or run the store; it only connects to it.

Data sources are external databases, caches, stores and message queues only; there
is no API key type. An app's credentials (an API key, a bot token, an HTTP API's
URL) are the workflow node's or agent connector's own fields (secrets are password
fields, stored encrypted: e.g. Slack/Discord `botToken`, Web Search `apiKey` and
`endpoint`, API Caller `token`), or a workload's own environment settings or secrets.

Read this when the task is: registering an external database/warehouse/bucket,
listing what the user already has connected, testing a connection, introspecting
its tables or objects before a workflow reads from it, or wiring a data source
into an app. For preparing synthetic fine-tuning data, see [Data Forge](#8-data-forge-synthetic-training-data-prep).

**Auth** follows `SKILL.md`: outside Strongly send `X-API-Key` to `$HOST/api/v1`;
inside Strongly (or from a workspace) the bearer is auto-injected against
`$STRONGLY_API_URL/api/v1`. Below, `$BASE` is whichever applies and, outside
Strongly:

```bash
BASE="$HOST/api/v1"; auth=(-H "X-API-Key: $STRONGLY_API_KEY")
# Inside Strongly (a workspace, app or job): BASE="$STRONGLY_API_URL/api/v1"; auth=()   # signed in as you, no key
```

Every endpoint below is a real `/api/v1` route. Only the four mutations, create
(`POST /data-sources`), update (`PATCH /data-sources/:id`), delete
(`DELETE /data-sources/:id`), and sharing (`/data-sources/:id/permissions`), need
the `datasources:write` scope; every other call, including the active
`POST /data-sources/:id/test` probe, needs `datasources:read`.

---

## 1. Data source vs addon

Do not confuse the two. They look similar (both surface a connection to your app)
but they are opposite in ownership:

- **Data source** (this file): an **external, user-managed** connection. You bring
  the host and credentials; the platform stores and injects them. It never
  provisions or backs up the store; that is the external system's job.
- **Addon** (`references/addons.md`): a **managed store the platform provisions**
  and runs for you (Postgres, Mongo, Redis, and so on) inside the cluster, with
  its own lifecycle, resources, and backups.

Pick a data source to reach data that lives somewhere the user already owns. Pick
an addon when you want Strongly to stand up and operate the store.

---

## 2. Discover the type keys and required fields

`type` is a **vendor key**, and the platform is the source of truth for the
accepted values: `GET /workflow-nodes/services/data-source-fields/{type}`
(`get_datasource_fields`) returns a type's fields, and answers an unknown type with
every type there is (databases, warehouses, document, graph and vector stores,
spreadsheets, object storage, queues). Any other value is rejected.

Watch the naming: it is **`postgres`, not `postgresql`** (`postgresql` is the
workflow NODE type, a different thing). Do not guess a key from the product name;
use the vendor key.

The `credentials` shape depends on the `type`. For a SQL database it is typically
`{ host, port, username, password, database }`; object stores take bucket/endpoint/
access-key fields; warehouses take their own. Confirm the exact fields for the
chosen type with `get_datasource_fields` before creating rather than assuming a
shape. A `select` field lists its `options`; a field with `showIf` applies, and is
required, only when that field has that value (e.g. `duckdb`: `connectionType`
`motherduck` takes `apiKey` and `database`, `s3` takes `path`, `region` and optional
keys). Create, update and the
connection test refuse (`400 validation-error`, naming each problem) a field the type
does not have (e.g. `bucket` for S3, whose field is `bucketName`) or a missing
required one.

**TLS.** Every connection to a data source (its test, metadata, columns and queries) verifies
the server's certificate: against the data source's CA when it names one, else the public roots.
Nothing connects unverified. SQL types (the PostgreSQL family, `mysql`, `mssql`, `questdb`;
`redshift`, which is always TLS) take, with `ssl: true`, `sslCa` (the PEM of the CA that signed a
server certificate no public authority signed) and `sslCert` / `sslKey` (a client certificate and
key). They are stored encrypted and never returned by list or get. A certificate that cannot be
verified answers `400 certificate-unverified` (the test: its `message`), saying to add the CA in
`sslCa`, that the CA given did not sign it, or that the server's certificate is expired or for
another host: ask the user for the CA PEM; never turn verification off. A data source to a
platform PostgreSQL add-on serving TLS uses the add-on's CA: `GET /addons/:id/ca-certificate`
(`caCertificate`; Python SDK `client.addons.ca_certificate(addon_id)`) into `sslCa`, with the
add-on's internal host (see `references/addons.md` section 13).

---

## 3. Create, list, get, update, delete

**Create.** Required: `name`, `label`, `type`, `credentials`. Optional:
`description`. The category is set from the type; sending one is refused.

```bash
curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' \
  "$BASE/data-sources" -d '{
    "name": "warehouse-prod",
    "label": "Production Warehouse",
    "type": "postgres",
    "credentials": { "host": "db.example.com", "port": 5432,
                     "username": "reader", "password": "…", "database": "analytics" },
    "description": "Read replica for reporting",
    "category": "warehouse"
  }'                                         # -> data.dataSourceId
```

**List / get / update / delete.** List supports `q`, `type`, `category`,
`status`, plus `limit`/`cursor`/`sort`. List and get responses **never include
credentials** (they are stripped server-side). Each carries `usageCount` and
`lastUsed`: the times a workload was given the data source (an app, workspace
or job deploy or start, or a workflow run) and when it last was.

```bash
curl -s "${auth[@]}" "$BASE/data-sources?type=postgres&q=warehouse"   # list
curl -s "${auth[@]}" "$BASE/data-sources/$DS_ID"                           # get one (no creds)
curl -s -X PUT "${auth[@]}" -H 'Content-Type: application/json' \
  "$BASE/data-sources/$DS_ID" -d '{"label":"Warehouse (RO)"}'             # partial update
curl -s -X DELETE "${auth[@]}" "$BASE/data-sources/$DS_ID"                # delete
```

Delete is refused while an app, workspace, job or workflow uses the data source.

Update accepts the same fields as create (`name`, `label`, `type`, `credentials`,
`description`, `category`); send only what changes.

---

## 4. Test the connection and check health

Two distinct calls, do not mix them up:

- **Active probe** `POST /data-sources/:id/test` opens a live connection now and
  returns the result. Run this after create or after changing credentials. It
  takes `datasources:read` (it probes, it does not mutate the row), not `write`.
- **Health snapshot** `GET /data-sources/:id/status` is read-only. It returns
  whatever the most recent test recorded on the row (`status`, `lastTestedAt`,
  `lastError`, `type`, `updatedAt`) without opening a new connection.

```bash
curl -s -X POST "${auth[@]}" "$BASE/data-sources/$DS_ID/test"    # live probe -> result
curl -s "${auth[@]}" "$BASE/data-sources/$DS_ID/status"          # last-known health
```

Report the real result. If `test` fails, surface the error and stop; do not claim
the source is connected.

---

## 5. Inspect the schema and browse objects

Before a workflow database node or an input mapping reads from a source, learn its
shape:

- `GET /data-sources/:id/metadata` lists what the source holds: databases,
  schemas, tables or collections, buckets, indexes or topics, with counts and
  sizes where the system reports them. Start here when you do not know the table
  names. An `mqtt` broker holds no catalogue and has none (the only type without).
- `GET /data-sources/:id/table-columns?table=<name>&schema=<optional>` returns one
  table's columns (name, type, nullable, key). Every type with tables or
  collections supports it; where the store declares no schema, fields come from
  a sample of its documents.
- `GET /data-sources/:id/objects?bucket=<opt>&prefix=<opt>` lists objects and
  folder prefixes inside an object-storage source (`s3`, `minio`, `gcs`,
  `azure-blob`). Omit `bucket` to use the source's configured bucket; pass
  `prefix` to descend into a folder. This is the discovery step before pointing a
  workflow or an AutoML import at a specific object key. It is not for database
  types (use `metadata` for those).

```bash
curl -s "${auth[@]}" "$BASE/data-sources/$DS_ID/metadata"                       # tables/collections
curl -s "${auth[@]}" "$BASE/data-sources/$DS_ID/table-columns?table=orders&schema=public"
curl -s "${auth[@]}" "$BASE/data-sources/$DS_ID/objects?prefix=exports/"        # object store
```

### Ask the data (read-only)

PostgreSQL-family (`postgres`, `timescaledb`, `greenplum`, `pgvector`, `supabase`,
`cockroachdb`) and `mysql` data sources can be queried read-only, once their owner marks them
read-only (`readOnlyCredentials: true` on create or `PATCH`: the credentials are a login the
database does not let write). The query runs in a read-only transaction; the data source is
named by id only (a body with a host, port, database or login is refused). Answers are cursor
pages: `data` the rows, `meta.columns`, `meta.total`, `meta.nextCursor`.

```bash
curl -s "${auth[@]}" -X POST "$BASE/data-sources/$DS_ID/query" \
  -H 'Content-Type: application/json' -d '{"sql": "SELECT id, status FROM orders ORDER BY id", "limit": 100}'
curl -s "${auth[@]}" "$BASE/data-sources/$DS_ID/table-rows?table=orders&schema=public"     # sample rows, paged
curl -s "${auth[@]}" "$BASE/data-sources/$DS_ID/table-profile?table=orders&schema=public"  # counts, nulls, distinct, min/max
```

---

## 6. Credentials and sharing

- `GET /data-sources/:id/credentials` returns the **decrypted** credentials
  (`datasources:read`). List and get never expose them; this is the only endpoint
  that does. Treat the response as sensitive, never log it.
- Sharing is the platform's one shape: `GET /data-sources/:id/permissions` (owner,
  members, visibility), `POST /data-sources/:id/permissions/members`
  `{ "userId", "role": "editor" | "user" }` ("editor" may change it, "user" only
  use it), `DELETE /data-sources/:dataSourceId/permissions/members/:userId`, and
  `PATCH /data-sources/:id/permissions` `{ "visibility": "public" | "private" }`.

```bash
curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' \
  "$BASE/data-sources/$DS_ID/permissions/members" \
  -d '{"userId": "<userId>", "role": "user"}'
```

---

## 7. Wire a data source into an app or workflow

You connect a data source by its **id**, not by copying its credentials.

- **Apps.** Pass the id in the `dataSources` array at app create/upload time. It
  then arrives in the running app under `STRONGLY_SERVICES` (a JSON env var), so
  the app reads the connection from there instead of hardcoding a host or
  password. See `references/apps.md` (Wiring: `STRONGLY_SERVICES`) for how to read
  it and match on `configId`.
- **Workflows.** A database SOURCE or destination node references the data source
  by id and reads from it at run time. Use `metadata` and `table-columns` (Section
  5) to learn the schema before building the node's query or mappings. See
  `references/workflows.md`.

Get the id from `GET /data-sources` (or the `dataSourceId` returned by create).
Never paste credentials into an app config or a node; wire the id and let the
platform inject the connection.

---

## 8. Data Forge (synthetic training-data prep)

Data Forge is a separate feature under `/data-forge`. It is not about connecting
external stores; it prepares **synthetic training data for fine-tuning**. The arc:
create a project, upload source documents, parse them into chunks, generate Q/A
pairs with a teacher LLM, review the pairs, then export the accepted set as a
dataset. Reads need `data-forge:read`, writes need `data-forge:write`.

**Projects.**

```bash
curl -s "${auth[@]}" "$BASE/ai-gateway/data-forge/embedding-models"                     # models semantic chunking may use
curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' \
  "$BASE/ai-gateway/data-forge/projects" \
  -d '{"name":"Handbook QA","chunk_strategy":"semantic","embedding_model_id":"<id>"}'   # -> project
curl -s "${auth[@]}" "$BASE/ai-gateway/data-forge/projects"                              # list
curl -s "${auth[@]}" "$BASE/ai-gateway/data-forge/projects/$P_ID"                        # get (counts, config, exports)
```

`chunk_strategy` is how documents are split: `semantic` (where the meaning
shifts, by `embedding_model_id`, required with it), `heading` (one chunk per
section), `paragraph` (the default) or `sliding_window` (fixed-size windows).
Change it with `PATCH /ai-gateway/data-forge/projects/:id` (the project's id, `$P_ID`) `{"config":{...}}` (only the
fields given change); it applies to documents parsed afterwards.

**Documents (two-step upload).** Get a presigned URL, PUT the bytes to it, then
register the document with the returned `s3_key`.

```bash
curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' \
  "$BASE/ai-gateway/data-forge/projects/$P_ID/uploads" \
  -d '{"fileName":"handbook.pdf","mimeType":"application/pdf"}'      # -> upload URL + s3_key
# PUT the file bytes to the returned URL, then:
curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' \
  "$BASE/ai-gateway/data-forge/projects/$P_ID/documents" \
  -d '{"name":"handbook.pdf","mime_type":"application/pdf","file_size":12345,"s3_key":"…"}'
```

**Parse, generate, review, export.** Parse documents into chunks, then start a
generation with a teacher model (`teacher_model_id` from
`GET /ai-gateway/data-forge/models`, `output_format` `chatml` or `alpaca`). Generation is
async; poll the generation by id.

```bash
curl -s -X POST "${auth[@]}" "$BASE/ai-gateway/data-forge/projects/$P_ID/parse"          # -> chunks (project's chunking)
curl -s "${auth[@]}" "$BASE/ai-gateway/data-forge/models"                      # teacher models
curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' \
  "$BASE/ai-gateway/data-forge/projects/$P_ID/generations" \
  -d '{"teacher_model_id":"<id>","output_format":"chatml","pairs_per_chunk":3}'   # -> generation
curl -s "${auth[@]}" "$BASE/ai-gateway/data-forge/projects/-/generations/$G_ID"                     # poll until complete
```

Review the pairs (`GET .../pairs`, filter by `status`/`quality_min`/`difficulty`),
edit or accept/reject them (`PATCH /ai-gateway/data-forge/projects/-/pairs/:id`, or
`POST .../pairs/bulk-action` with `action` + `pair_ids`), then export the accepted
set (`POST .../exports` with a `format` such as `jsonl`, and `volumeId` of a SHARED
volume or `newVolumeName`; a project volume is refused with 400 naming it as a
project volume) and fetch the versioned result (`GET .../exports/:version`). `GET .../analytics` gives status/quality/
difficulty distributions; `GET .../generations/:id/logs` helps debug a stalled run.

---

## 9. Endpoint reference

Data sources:

| Method | Path | Purpose |
|---|---|---|
| GET | `/data-sources` | List (filter by `q`, `type`, `category`, `status`; paginated) |
| GET | `/data-sources/stats` | The list's counts with its filters: `{ total, byStatus, byType, byCategory, usageCount }` (rows `{ <field>, total }`, most first; `usageCount` = launches added up), not a page |
| GET | `/data-sources/:id/time-series` | Its launches over time (`window` `24h` hourly, `7d`/`30d` daily): points `{ timestamp, launches, users }` (users = different people launched for), every bucket a point |
| POST | `/data-sources` | Create (`name`, `label`, `type`, `credentials` required) |
| GET | `/data-sources/:id` | Get one (credentials stripped) |
| PATCH | `/data-sources/:id` | Update (partial) |
| DELETE | `/data-sources/:id` | Delete |
| POST | `/data-sources/:id/test` | Active connection probe |
| GET | `/data-sources/:id/status` | Read-only health snapshot |
| GET | `/data-sources/:id/metadata` | List tables/schemas/collections |
| GET | `/data-sources/:id/table-columns` | Introspect one table's columns (`table` required) |
| GET | `/data-sources/:id/objects` | Browse an object-storage bucket (`bucket`, `prefix`) |
| POST | `/data-sources/:id/query` | Read-only SQL query, rows a page at a time (`sql`, `limit`, `cursor`; read-only data sources only) |
| GET | `/data-sources/:id/table-rows` | A table's rows, paged (`table`, `schema`, `limit`, `cursor`) |
| GET | `/data-sources/:id/table-profile` | A table's column profile (`table`, `schema`) |
| GET | `/data-sources/:id/credentials` | Decrypted credentials (sensitive) |
| GET/PATCH | `/data-sources/:id/permissions` | Who can reach it / set `visibility` |
| POST | `/data-sources/:id/permissions/members` | Share with a user (`userId`, `role`) |
| DELETE | `/data-sources/:dataSourceId/permissions/members/:userId` | Stop sharing with a user |

Data Forge:

| Method | Path | Purpose |
|---|---|---|
| GET / POST | `/ai-gateway/data-forge/projects` | List / create projects |
| GET / PATCH / DELETE | `/ai-gateway/data-forge/projects/:id` | Get / update / delete a project |
| POST | `/ai-gateway/data-forge/projects/:id/stop` | Stop everything it runs: its parse and every generation in flight (chunks and pairs made so far are kept) |
| POST | `/ai-gateway/data-forge/projects/:id/uploads` | Presigned upload URL for a document |
| GET / POST | `/ai-gateway/data-forge/projects/:id/documents` | List / register documents |
| DELETE | `/ai-gateway/data-forge/projects/:projectId/documents/:id` | Delete a document |
| GET | `/ai-gateway/data-forge/projects/:id/chunks` | List parsed chunks (paginated) |
| PATCH | `/ai-gateway/data-forge/projects/:projectId/chunks/:id` | Edit a chunk |
| POST | `/ai-gateway/data-forge/projects/:id/parse` | Parse documents into chunks |
| POST | `/ai-gateway/data-forge/projects/:id/generations` | Start a Q/A generation run |
| GET | `/ai-gateway/data-forge/projects/:id/generations` | List generation runs |
| GET | `/ai-gateway/data-forge/projects/-/generations/:id` | Poll a generation run |
| GET | `/ai-gateway/data-forge/projects/-/generations/:id/logs` | Generation run logs |
| POST | `/ai-gateway/data-forge/projects/-/generations/:id/cancel` | Cancel a run |
| GET | `/ai-gateway/data-forge/projects/:id/pairs` | List Q/A pairs for review (filterable) |
| PATCH | `/ai-gateway/data-forge/projects/-/pairs/:id` | Edit / set status on a pair |
| POST | `/ai-gateway/data-forge/projects/:id/pairs/bulk` | Accept/reject many pairs |
| POST | `/ai-gateway/data-forge/projects/:id/exports` | Export accepted pairs as a dataset |
| GET | `/ai-gateway/data-forge/projects/:projectId/exports/:version` | Get a versioned export |
| GET | `/ai-gateway/data-forge/projects/:id/analytics` | Project analytics |
| GET | `/ai-gateway/data-forge/models` | Teacher models for generation |

---

## Checklist
- [ ] Data source (external, you bring credentials) vs addon (platform-provisioned) chosen correctly; addons live in `references/addons.md`.
- [ ] `type` is the vendor key from Section 2 (`postgres`, not `postgresql`); `credentials` shape matches the type.
- [ ] A private-CA SQL server: its CA PEM in `sslCa` (with `ssl: true`); a `certificate-unverified` answer is fixed with the right CA, never by skipping verification.
- [ ] After create or a credential change, run `POST /data-sources/:id/test` and report the real result; do not claim connected on a failed probe.
- [ ] Introspect with `metadata` then `table-columns` (databases) or `objects` (object stores) before a workflow reads from the source.
- [ ] Credentials never pasted into app configs or nodes; wire the data source **id** (via `dataSources` -> `STRONGLY_SERVICES`, see `references/apps.md`).
- [ ] `GET /data-sources/:id/credentials` output treated as sensitive, never logged.
- [ ] Data Forge is training-data prep, not a store connection; generation is async, poll the generation by id before exporting.
