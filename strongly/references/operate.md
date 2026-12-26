# Operate: verify, fix, watch, rightsize, test

Building something is half the job; this reference is the other half: proving a
deploy worked, fixing what failed from its own logs, watching what runs, sizing it
to what it uses, and testing it with saved cases. Every step names the real route;
each area's reference has the full parameters.

## 1. The evidence rule

A call that was accepted is not a result. A deploy that started, a build that was
queued or a run that began proves nothing until its own status says it finished
well. Report success only from a status you read after the work ended (a build
`completed`, a rollout `complete`, an execution `completed`), and when it failed,
say why from its logs, not from a guess.

## 2. Verify an app deploy

1. Build: `POST /apps/:id/rebuild` (new source) or `POST /apps/:id/deploy` (the
   built image). Then poll `GET /apps/:id/build-status` until `completed` or
   `failed` (`waiting` is there while the build waits for a machine).
2. Rollout: poll `GET /apps/:id/status` until `rollout.status` is `complete` (the
   new version is fully rolled out and ready) or `failed`. A failed rollout carries
   `rollout.reason`, `rollout.logTail` (the app's last log lines) and, for an update
   of a serving app, `rollout.rolledBackTo`: the earlier version keeps serving while
   `status` stays `running`. `deployError` is the same failure in one sentence.
3. Health: read the running app's own lines with `GET /apps/:id/logs` (`since`,
   `level`, `limit`, `cursor`) and measure it with `GET /apps/:id/metrics` (CPU and
   memory against its size, network, response time); `GET /apps/:id/time-series`
   gives the history.

## 3. Fix a failed build

`GET /apps/:id/build-logs` (`level=error` first, then every line) is the only place
that says why a build failed: the compiler, pip or npm output. Fix the source in the
workspace, then `POST /apps/:id/rebuild` and verify again (section 2). Never
redeploy without reading it. `POST /apps/:id/build-logs/download` gives the whole
log as a file.

## 4. Watch workflows and agents

- A workflow's state: `GET /workflows/:id/status`; its runs:
  `GET /workflows/:id/executions`, or every workflow's at once with
  `GET /workflows/-/executions` (`status=failed` for the failures).
- One run: `GET /workflows/-/executions/:id` (its status and error), its spans
  `GET /workflows/-/executions/:id/spans` (each node's timing, input and output),
  its lines `GET /workflows/-/executions/:id/logs`, its AI usage
  `GET /workflows/-/executions/:id/ai-usage`.
- Messages a run could not deliver: `GET /workflows/:workflowId/dead-letters`, then
  `POST /workflows/-/dead-letters/:id/retry` once the cause is fixed, or
  `POST /workflows/-/dead-letters/:id/discard`.
- Alerts when runs fail or slow down: `GET /workflows/alert-rules`,
  `POST /workflows/alert-rules`, `PATCH /workflows/alert-rules/:id`,
  `DELETE /workflows/alert-rules/:id`; what fired: `GET /workflows/alerts`.
- An agent: `GET /agents/:id/status` and `GET /agents/:id/logs`.

## 5. Rightsize

`GET /finops/costs/savings` lists the resources whose pods used under 40% of the CPU
and memory they requested, with the cost of the unused share. For an app, add-on or
self-hosted model each recommendation carries `currentRequests`,
`proposedRequests` (measured use with headroom), and the update that applies it
(`updateTool`, `updateArguments`; for an app that is `PATCH /apps/:id`). Show the
change and apply it only after the user agrees. `GET /finops/costs/efficiency`
gives used against requested, overall and per group.

## 6. Test with saved test cases

A workflow or an agent keeps test cases: an input (a workflow) or a question (an
agent) with what a good answer is.

- Workflows: `GET /workflows/:id/test-cases`, `POST /workflows/:id/test-cases`;
  run the case's input, then score that run:
  `POST /workflows/:workflowId/test-cases/:id/score` `{ executionId }`.
- Agents: `GET /agents/:id/test-cases`, `POST /agents/:id/test-cases`; ask the
  question in a thread, then `POST /agents/:agentId/test-cases/:id/score`
  `{ threadId, runId }`.

Run every saved case after a change, before saying it works.

## 7. GitHub from your workspace

A GitHub-backed project (`references/projects.md` section 2) checks its repository
out in the workspace with the user's own SSH key, so `git commit` and
`git push origin <branch>` work in the workspace terminal as the user. When the user
has connected a GitHub token (`references/account.md`, `GET /me/github-connection`),
the workspace also has it as `GH_TOKEN` from its next start, so `gh` works as them:
`gh pr create --fill --base main`, `gh pr checks`, `gh pr view --web`. Never print
or echo the token. Without a token, push the branch and give the user GitHub's
compare link (`https://github.com/<owner>/<repo>/compare/<branch>`); a token in
Profile > Integrations enables pull requests. A workspace whose record says
`githubTokenChanged: true` keeps its earlier token until restarted.

## 8. After a platform update: `platformUpdatePending`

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
