# Account

Your **account** is your identity on the platform (profile, roles), the
**organization** you belong to (its members, pending invitations, and shared
credit balance), your **notifications** plus mobile push registration, and your
**Inbox** (the messages agents such as STAN send you).
Everything here is reachable through the same `/api/v1` REST API as the rest of
the platform.

Read this when the task is: reading or updating the signed-in user's own
profile, deleting your own account, seeing who is in your organization, inviting
or removing teammates, checking the organization's credit balance and credit
transactions, working with your notifications and registering a mobile push
device, or reading and managing your Inbox messages and how they are forwarded to your
email and your phones (push).

**Auth** follows the two-context rule in `SKILL.md`: outside Strongly you send
`X-API-Key` to `$HOST/api/v1`; inside Strongly the platform injects the bearer
and you set no auth header. Below, `$BASE` is whichever applies, and `auth` is
the header array for the outside-Strongly case:

```bash
BASE="$HOST/api/v1"; auth=(-H "X-API-Key: $STRONGLY_API_KEY")
# Inside Strongly (a workspace, app or job): BASE="$STRONGLY_API_URL/api/v1"; auth=()   # signed in as you, no key
```

Most of this is self-serve on your own record. Actions that manage other users,
or that change the organization and its members, need a higher scope and an
admin or org-owner role; those are called out below and never assumed.

---

## 1. Your account (current user)

The self-serve endpoints act only on the authenticated caller. `GET /users`
and `GET /users/:id` answer each user as exactly `_id`, `username`, `email` and
`role` (`admin`, `developer`, `app`, or `null`); `_id` is what `/users/:id` takes.
An app user (`role` `app`) holds no API keys: they use the platform only through
their app, and a user changed to `app` loses every key they held. An app user
sees only themselves in `GET /users`.
`GET /me` answers you: your `_id`,
`username`, `email` and `role`, your `organization` (`_id`, `role`,
`isSolo`: that is the org id used in sections 2 and 3), the
`apiKey` the call used (its `_id`, `name`, `keyPrefix`, `scopes`, `expiresAt`) and
`homeAppId` (an app user's Home App, else `null`). An app user's own credential
reaches only `GET /me`, `GET /me/app-cards`, `DELETE /me/app-sign-ins/:id` and
`DELETE /me`; everything else answers `403` `app-user-restricted`.

Your own API keys, app sign-ins and GitHub connection need `credentials:read`
(list, read) or `credentials:write` (create, rotate, revoke, delete, sign out,
connect or disconnect GitHub). No bundle but
`developer` includes them (`read-only` does not), so a key made for one job
cannot list or change your other keys unless you name these scopes on it.

| Method | Path | Purpose | Scope |
|---|---|---|---|
| GET | `/me` | You: `_id`, `username`, `email`, `role`, `homeAppId`, `organization`, `apiKey` | (any key) |
| GET | `/me/app-cards` | The apps you may open, as cards, your Home App first: `_id`, `name`, `displayName`, `thumbnail` (icon data URL), `available` (opens now); nothing else of an app (`limit`, `cursor`) | (any key) |
| PATCH | `/me` | Update your own profile (`name`) | `users:write` |
| DELETE | `/me` | Delete your own account: revokes your API keys and login tokens, schedules data erasure; the account is archived with its memberships | `users:write` |
| POST | `/me/api-keys` | Create one of your API keys (`name`, `scopes`, `expiresInDays?`); the secret is shown once | `credentials:write` |
| GET | `/me/api-keys` | Your API keys, never their secrets (`status`: `active`, `revoked`, `expired`) | `credentials:read` |
| POST | `/me/api-keys/:id/revoke` | Revoke one: it stops working at once and stays listed as `revoked`; 409 if already revoked | `credentials:write` |
| DELETE | `/me/api-keys/:id` | Delete one that no longer works (revoked or expired); 409 for a key that still works (revoke it first) | `credentials:write` |
| POST | `/me/api-keys/:id/rotate` | Rotate one: a new key with the same name, scopes and expiry; the old one is revoked | `credentials:write` |
| GET | `/me/app-sign-ins` | The apps signed in as you: each install of the Strongly iPhone app and of a connected app (`_id` = the install, `clientId`, `appId`, `appName`, `deviceName`, `platform`, `signedInAt`, `lastUsedAt`, `expiresAt`); each install has its own credential, so signing in on one never signs out another; browsers are not listed (`limit`, `cursor`) | `credentials:read` |
| DELETE | `/me/app-sign-ins/:id` | Sign one install out: its key and sessions stop working at once, nothing else; 404 for an install with nothing signed in | `credentials:write` |
| GET | `/me/github-connection` | Your GitHub connection (the personal access token STAN's read-only GitHub tools use, and your own workspaces get as `GH_TOKEN`): `{ connected, login, scopes, connectedAt }`; only `{ connected: false }` when not connected; never the token. `scopes` is a classic token's OAuth scopes, empty for a fine-grained token. STAN tool `get_github_connection` | `credentials:read` |
| PUT | `/me/github-connection` | Connect GitHub or replace the token kept: `{ token }`, checked with GitHub (`GET /user`) first; answers the view above. `400 validation-error` missing, not a token, or GitHub refused it (wrong, expired, revoked); `429` GitHub rate limited the check; `503 backend-unavailable` GitHub unreachable. Fine-grained token (limit it to the repositories needed): read access to Contents and Metadata, plus write access to Contents and Pull requests to push and open pull requests from your workspaces; classic: `repo` + `read:org`. Stored encrypted; your running workspaces get `githubTokenChanged: true` until restarted. No STAN tool: a token is never passed through a conversation | `credentials:write` |
| POST | `/me/github-connection/approve` | Let a token saved before workspaces could get it (`workspaceUseApprovedAt: null`) reach your own workspaces as `GH_TOKEN` from their next start; until then it reaches none (STAN's read tools keep it). A `PUT` save approves its token. `404` when not connected. No STAN tool: the owner approves it | `credentials:write` |
| DELETE | `/me/github-connection` | Disconnect GitHub: the token is removed (`204`); nothing on GitHub changes. STAN tool `disconnect_github` (only when the user asks) | `credentials:write` |
| GET | `/users` | List users visible within your organization, each `_id`, `username`, `email`, `role` (`q`, `active`, `limit`, `cursor`, `sort`); an archived user is never listed, and `GET /users/:id` answers `404` for one | `users:read` |
| GET | `/users/:id` | Another user in your organization: `_id`, `username`, `email`, `role` (visibility-filtered) | `users:read` |

```bash
# Capture your org id for later sections
ORG_ID=$(curl -s "${auth[@]}" "$BASE/me" | jq -r '.data.organization._id')

# Update your display name
curl -s -X PATCH "${auth[@]}" -H 'Content-Type: application/json' \
  -d '{"name":"Ada Lovelace"}' "$BASE/me" | jq '.data'
```

`DELETE /me` is irreversible and locks you out immediately; it only ever
targets the caller (there is no id or body), so it can never delete anyone else.

### GitHub: what STAN reads with your token

A user connects GitHub in **Profile > Integrations > GitHub Access Token** (or with
`PUT /me/github-connection` from their own program). STAN then reads their GitHub,
read-only, with these STAN tools (not REST routes; each refuses with where to connect
GitHub when it is not connected): `list_github_organizations`,
`list_github_repositories` (`org?`; every page), `get_github_repository`,
`get_github_repository_tree` (`ref?`; a folder's tree sha reads a truncated tree's
missing part), `read_github_file` (`path`, `ref?`), `search_github_code` (`q` in
GitHub code search syntax, `page?`, 100 a page), `list_github_workflows` and
`list_github_releases` (`page?`). These tools never write to GitHub.

### GitHub in your own workspace: `GH_TOKEN`

Once saved or approved under that wording (`workspaceUseApprovedAt`), the same token reaches only its owner's own workspaces, as the environment variable
`GH_TOKEN`, from the workspace's next start or restart: `gh` (pull requests, checks,
releases) and git over HTTPS act as the user, under GitHub's own repository
permissions. It is never given to apps, jobs, agents or workflows, never shown, and
redacted from logs and stored specs. A workspace that sets its own `GH_TOKEN`
variable keeps it. After the token is connected, replaced or removed, a running
workspace carries `githubTokenChanged: true` (`GET /workspaces/:id`) and keeps the
earlier token until restarted (`POST /workspaces/:id/restart`; ask the user first,
it ends open terminals). See `references/projects.md` for a GitHub-backed project's
code and `references/operate.md` section 7 for the push and pull request steps.

Its skill `compare-my-stack-with-strongly` answers "what do I get from Strongly that
I don't have", "compare my stack with Strongly" or "where are the opportunities for
Strongly": it checks `get_github_connection`, reads every repository (README,
dependency manifests, CI, infrastructure, AI/ML usage; archived repositories and
forks left out unless asked), builds the live Strongly inventory, and reports what
Strongly adds, where the user already has an equivalent, and the opportunities
ranked, each claim citing a repository and file path.

```bash
# Connect GitHub with a token held in an environment variable (never echo it)
curl -s -X PUT "${auth[@]}" -H 'Content-Type: application/json' \
  -d "$(jq -n --arg t "$GITHUB_TOKEN" '{token: $t}')" "$BASE/me/github-connection" | jq '.data'

# Is it connected, and as whom
curl -s "${auth[@]}" "$BASE/me/github-connection" | jq '.data'

# Disconnect
curl -s -X DELETE "${auth[@]}" "$BASE/me/github-connection" -o /dev/null -w '%{http_code}\n'
```

---

## 2. Organization, members, and invitations

Reading the organization and its members is self-serve for members
(`organizations:read`). Changing the organization, removing members, changing a
member's role, and inviting or cancelling invitations all require
`organizations:write` and are restricted to an org owner or admin.

Every account belongs to exactly one organization, so nobody is added to one by
id: a person joins an organization only by invitation, sent to an email address
with no account yet, and signs up into it from the invitation.

Show an organization to a person by its `label`, `<owner> (<organization id>)`
(for example `Zack Hudson (org-zack-hudson-7ohe2kqcw)`), the format every
Strongly list uses. Names need not be unique. A person's own organization is
`<name>'s Organization`, from their account's name; a user's name and an
organization's name are never empty or an email address (`400`). An
organization is archived only when it holds nothing (`422 resource-in-use`
otherwise): transfer or delete its resources first. An archived organization is never
listed (`status` takes `active` or `suspended`) and `GET`/`PATCH /organizations/:id`
answer `404` for it, so the API never brings one back.

| Method | Path | Purpose | Scope |
|---|---|---|---|
| GET | `/organizations` | List organizations you belong to (`status`, `limit`, `cursor`) | `organizations:read` |
| GET | `/organizations/:id` | Get one organization | `organizations:read` |
| PATCH | `/organizations/:id` | Update the organization (owner/admin) | `organizations:write` |
| GET | `/organizations/:id/members` | List members, enriched with names and emails | `organizations:read` |
| PATCH | `/organizations/:organizationId/members/:id` | Change a member's `role` (owner/admin) | `organizations:write` |
| DELETE | `/organizations/:organizationId/members/:id` | Remove a member (owner/admin) | `organizations:write` |
| POST | `/organizations/:id/invitations` | Invite by `email` + `role` (owner/admin) | `organizations:write` |
| GET | `/organizations/:id/invitations` | List pending invitations | `organizations:read` |
| DELETE | `/organizations/:organizationId/invitations/:id` | Cancel a pending invitation (owner/admin) | `organizations:write` |

```bash
# Who is in my org
curl -s "${auth[@]}" "$BASE/organizations/$ORG_ID/members" | jq '.data'

# Invite a teammate (owner/admin)
curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' \
  -d '{"email":"teammate@example.com","role":"member"}' \
  "$BASE/organizations/$ORG_ID/invitations" | jq '.data'
```

Member ids and invitation ids come from the `members` and `invitations` list
responses; pass them as the last `:id`.

---

## 3. Credits and transactions

Credits exist only when billing is enabled (otherwise `409 billing-disabled`).
They are held at the organization level and read by the organization's owner
(`organizations:read`). Amounts are whole credits
(their dollar price is the platform's plan catalog: a purchase answers its
`chargeCents`), and every amount field's name ends in `Credits`.

| Method | Path | Purpose | Scope |
|---|---|---|---|
| GET | `/organizations/:id/credits` | `balanceCredits` = `planCreditsBalance` + `grantCreditsBalance` + `additionalCreditsBalance`; `planMonths` (this month's plan credits: `issuedCredits`, `usedCredits`, `remainingCredits`, `expiresAt`), `nextPlanMonth` (`amountCredits`), `grantPeriods`, `overdraftCredits` (what is owed), `lifetimeAddedCredits`, `lifetimeUsedCredits`, `autoPurchase`; on Strongly Cloud `allowance` (`allowanceCredits`, `usedCredits`, `remainingCredits`, `renewsAt`, `lots`) | `organizations:read` |
| POST | `/organizations/:id/credit-purchases` | Buy additional credits: `{ "credits": <a whole number, at least the minimum purchase> }`; returns `amountCredits`, `chargeCents` (what Stripe charges, US cents: 1,000 credits cost $10.00) and a Stripe Checkout `url` to pay at. Strongly Cloud: `paymentMethod` `checkout` (default) or `saved-card` (charged now; returns `purchaseId`, `amountCredits`, `chargeCents`, `status`, `expiresAt`; send an `Idempotency-Key` header so a retry charges once) | `organizations:write` |
| GET | `/organizations/:id/credit-purchases` | Strongly Cloud: unexpired purchases (bought or auto-refilled), soonest-expiring first: `purchasedAt`, `expiresAt`, `issuedCredits`, `usedCredits`, `remainingCredits` (`limit`, `cursor`) | `organizations:read` |
| GET | `/organizations/:id/credit-settings` | Strongly Cloud: `lowBalanceAlert` (`enabled`, `thresholdPercent`, `thresholdCredits`), `autoRefill` (`enabled`, `thresholdPercent`, `thresholdCredits`, `amountCredits`, `maxPerDay`, `refillsToday`, `disabledReason` `payment_failed`), `baseCredits` (the plan's monthly credits) | `organizations:read` |
| PATCH | `/organizations/:id/credit-settings` | Strongly Cloud: change only the fields given: `lowBalanceAlert {enabled, thresholdPercent 1-100}`, `autoRefill {enabled, thresholdPercent 1-100, amountCredits (a whole number, at least 1000), maxPerDay 1-10}` (owner/admin) | `organizations:write` |
| GET | `/organizations/:id/transactions` | Credit transaction history (`type`, `q`, `sort` one of `createdAt`, `type`, `description`, `amountCredits`, `balanceAfterCredits`; `limit`, `cursor`); each has `amountCredits`, `balanceBeforeCredits`, `balanceAfterCredits` | `organizations:read` |
| GET | `/organizations/:id/credit-grants` | The org's credit grants, each with per-month issued/used/expired/remaining | `organizations:read` |
| GET | `/organizations/:organizationId/credit-grants/:id` | One credit grant | `organizations:read` |
| GET | `/organizations/:id/credit-resets` | Strongly Cloud: the allowance resets Strongly gave your organization, newest first (`note`, `expiresAt`, `status` one of `available`, `applying`, `applied`, `expired`, `revoked`; once applied `restoredCredits` and `overdraftPaidCredits`); owner and org admins | `organizations:read` |
| POST | `/organizations/:organizationId/credit-resets/:id/apply` | Owner or org admin: refill this month's allowance to its full amount, once; `overdraftPaidCredits` of `restoredCredits` paid an overdrawn balance first | `organizations:write` |

Credit grants and allowance resets are given by Strongly; your organization reads them and applies a reset.

```bash
curl -s "${auth[@]}" "$BASE/organizations/$ORG_ID/credits" | jq '.data'
curl -s "${auth[@]}" "$BASE/organizations/$ORG_ID/transactions?limit=50" | jq '.data'
```

How credits work (the user guide's "How Credits Work" page says the same):

- Your plan's credits are added at the start of each month and expire at the end of that month. An annual plan adds each month's credits at the start of that month too.
- On Strongly Cloud every additional credit expires: purchased credits 12 months after their purchase, each purchase on its own, and credit Strongly adds 12 months after it is added. Elsewhere credit added for your organization never expires. All of it is forfeited with the rest of your credits when your subscription ends. You can buy any whole number of credits from the platform's minimum purchase; the purchase answer's `chargeCents` is what it costs.
- A credit grant adds a set amount of credit every month for a number of months. Each month's grant credit expires at the end of that month; it never rolls over (`grant_credit`, `grant_expiry`). On Strongly Cloud a grant can say otherwise (`creditExpiry` `annual`): each month's credit then expires 12 months after it was added. Started months never change; a `PATCH` applies to the months to come.
- Plan and grant credit is used first, the soonest-expiring first. Additional credits are used only after it runs out.
- Usage is always charged in full. If it takes your balance below zero, the next credit that arrives (plan, grant or additional) pays off what you owe first (`overdraft_payoff`, `reference.paidCredits`).
- When your balance is zero or below, new launches are refused and running workloads are stopped; your data is kept while your subscription lasts. Credit that makes the balance positive lets you launch again; you restart your workloads yourself. A renewal payment that fails stops nothing while it is retried: no new credits are added until it is paid, and your workloads keep running on the credits you hold; if it keeps failing, your subscription ends. When your subscription ends without renewal, your data is kept 30 days and then deleted. Deleting your account or closing your organization deletes its data at once.
- A move to a higher plan takes effect at once. You pay the difference between the two plans' prices for the time left in your current month (on an annual plan, in your current year), and the difference between the two plans' monthly credits for the time left in your current month is added to the plan credits you have, expiring when they do (`upgrade_credit`). Your renewal date does not change; from it you pay the new plan's full price and get its full credits. A move to a lower plan takes effect at your next renewal. A switch between monthly and annual billing takes effect at your next renewal, with nothing charged before it. A cancel takes effect at the end of the period you have paid for.
- When your subscription ends, every credit you still have (plan, grant and additional) is forfeited. Usage up to the end is paid from it first (`credit_forfeiture`: `reference.planCredits`, `grantCredits`, `additionalCredits`).
- No money is refunded: not when you cancel, not when you move to a lower plan, and not for unused plan, grant or additional credits.
- Usage is charged in credits; a usage charge carries what was charged, not how it was worked out. For what each resource cost, use FinOps.

On Strongly Cloud (the credit-settings and `GET` credit-purchases routes answer `404` elsewhere):

- Purchased credits expire 12 months after their purchase, each purchase on its own; an auto-refill is a purchase. Credit left at expiry is a `credit_purchase_expiry` transaction. They are forfeited with the rest of your credits when your subscription ends.
- Plan and grant credit is used first, the soonest-expiring first. Purchased credits and credit added by Strongly are used only after it runs out, the soonest-expiring first.
- The low-balance alert and auto-refill are both off by default. Thresholds are a percent of the plan's monthly credits (20% of a $50 month is $10.00).
- The alert notifies the owner and admins once per fall to the threshold (in the app always, by email if their email setting is on), again only after the balance is back above it; with it on they are also told 14 days before a purchase, or credit Strongly added, expires.
- Auto-refill charges the saved card `amountCredits` when the balance falls below its threshold, at most `maxPerDay` a day. A declined card, or one that needs authentication, credits nothing and turns auto-refill off (`disabledReason: payment_failed`; owner and admins notified) until it is turned on again. Refill history: `transactions?type=auto_purchase`.
- A saved-card purchase the bank wants confirmed answers `authentication-required` (402): use `checkout`. A declined card: `card-declined` (402). No saved card: `no-saved-card` (409).
- An organization whose plan is from AWS Marketplace pays on its AWS bill (`GET …/spending-limits`: `billedThrough: aws-marketplace`). Its owner or an admin buys credits on the Billing page; `POST …/credit-purchases` answers `conflict` (409). Auto-refill adds its purchases to the AWS bill. The plan is changed, renewed and canceled in AWS Marketplace.
- Confirm the amount with the user before buying credits or turning auto-refill on.
- Only the organization's owner or an admin buys or changes settings; other members get `403`.

---

## 4. Notifications and push device

Notifications belong to the signed-in user; every read and mutation is scoped to
you, and ownership is checked on the single-notification routes. Registering a
push device mutates your user record, so it needs a write scope.

| Method | Path | Purpose | Scope |
|---|---|---|---|
| GET | `/me/notifications` | List your notifications, newest first (`q` on title and message, `unreadOnly`, `limit`, `cursor`) | `notifications:read` |
| GET | `/me/notifications/unread-count` | Count of your unread notifications | `notifications:read` |
| GET | `/me/notifications/stats` | Every notification of yours counted: `{ total, unread, byType[{type, total, unread}] }` (not a page) | `notifications:read` |
| POST | `/me/notifications/mark-all-read` | Mark all your notifications read; answers `{ count }` | `notifications:write` |
| PATCH | `/me/notifications/:id` | `{ read }`: mark one of your notifications read or unread; answers the notification | `notifications:write` |
| DELETE | `/me/notifications/:id` | Delete one of your notifications (`204`) | `notifications:write` |
| POST | `/me/push-devices` | Register an APNs/device push token (`token`, optional `platform`, default `ios`); answers the device (`201`) | `notifications:write` |
| DELETE | `/me/push-devices/:id` | Unregister one of your devices by its push token (`204`) | `notifications:write` |

```bash
# Unread inbox and count
curl -s "${auth[@]}" "$BASE/me/notifications?unreadOnly=true" | jq '.data'
curl -s "${auth[@]}" "$BASE/me/notifications/unread-count" | jq '.data.count'

# Mark all read, then clear one
curl -s -X POST "${auth[@]}" "$BASE/me/notifications/mark-all-read" | jq '.data.count'
curl -s -X DELETE "${auth[@]}" "$BASE/me/notifications/$NOTIF_ID" | jq '.data'

# Register a mobile push token (from the mobile app after the user grants push)
curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' \
  -d '{"token":"<apns-hex-token>","platform":"ios"}' \
  "$BASE/me/push-devices" | jq '.data'
```

The platform registers the token for push delivery and keeps it on your user
record, so re-registering the same token is safe and just refreshes its
timestamp. A platform where push is not set up answers `503`; a refused
registration answers `502`.

```bash
# Unregister a device (the id is its push token)
curl -s -X DELETE "${auth[@]}" "$BASE/me/push-devices/<apns-hex-token>" -o /dev/null -w '%{http_code}\n'
```

---

## 5. Agent Inbox

The Agent Inbox (`/inbox` in the UI, opened from the mail icon in the header, left of
the notifications bell) holds the messages agents send the user while they are away: results,
reports, alerts, and the asks STAN waits on them for (an approval, a question, a
credential). STAN sends them, and so does an agent whose `inboxMessages` setting is on
(Personality > "Send me inbox messages", off by default; agents.md): its updates and
questions, which the user answers in the chat via Open in chat. An agent's call that a
governance policy holds (governance.md section 1.1) also waits here, one message per
approver (the run's person, or each of the rule's reviewers), naming the policy and rule:
Approve counts their OK (`POST /agents/:agentId/runs/:id/approve`), Decline tells the agent
no, with the reason they give, if any (`POST /agents/:agentId/runs/:id/reject`; the message's
`decision.reasonGiven` says whether the agent was given it); once the hold is decided the conversation goes
on in a new run. Answering in the chat, or sending a new message there, settles it. A call
STAN holds by the user's own approval rules (section 5.2) waits here too. It is separate from
notifications (the bell, `/notifications`), which carry platform events.

Messages belong to the signed-in user: another user's message answers `404
not-found`, the same as one that does not exist. A message has `_id`, `from`
(`{ kind, id, name }`: `kind` `stan`, `agent`, `workflow` or `governance`), `kind` (`update`, `approval`, `question`,
`credentials`), `priority` (`normal`, `high`,
`urgent`), `subject` (one line), `body` (Markdown), `chat` (`{ stanSessionId }`,
the STAN session it came from, when it has one; open it at
`/home?stanSession=<id>`; an agent's message has `{ agentId, threadId }`), `read`,
`starred`, `archived` (booleans), `readAt` and `archivedAt` (while set), `createdAt`, and
`deliveries` per channel the user forwards their inbox on (section 5.1): `email` and `push`,
each `{ state, sentAt?, to? }` with `to` masked (`j***@example.com`, `2 phones`). An agent's question (`kind: "question"` with no `source`) is
answered in the conversation it came from, not here.

An ask (`approval`, `question`, `credentials`: a STAN run paused in a session while
the user was away) also has `source` (`{ type: "stan_run", sessionId, runId }`),
`ask` (`{ question, actionSummary?, credential?: { kind, label, fields: [{ key,
label }] }, argsHash }`; never a credential value), `allowedActions` (approval:
`approve`, `reject`, `reply`; question: `reply`; credentials: none) and `state`:

| `state` | UI badge | Meaning |
|---|---|---|
| `pending` | Needs you | STAN waits on the answer |
| `answered` | Answered | Answered in the inbox; `decision` is `{ action, by, at, channel, text?, runId }` (`channel`: `inbox`, or `email-link` or `push-link` when answered on the page a forwarded message's link opened, signed in, or `email-reply` when answered by replying to its email; `runId`: the STAN run the answer started) |
| `superseded` | Settled | Settled elsewhere; `superseded` is `{ at, reason }`, `reason` `answered-in-chat` (answered in the chat or the credential given in its form), `conversation-deleted` or `run-ended` |

| Method | Path | Purpose | Scope |
|---|---|---|---|
| GET | `/me/inbox-messages` | Your messages of a folder, newest first: `folder` (`inbox` = not archived, the default; `starred` = starred, archived or not; `archived`), `unreadOnly`, `q` (subject and body), `limit`, `cursor`. STAN tool `list_inbox_messages` | `inbox:read` |
| GET | `/me/inbox-messages/unread-count` | `{ count }`: unread messages not archived. STAN tool `get_unread_inbox_count` | `inbox:read` |
| GET | `/me/inbox-messages/:id` | One message; reading it does not mark it read. STAN tool `get_inbox_message` | `inbox:read` |
| PATCH | `/me/inbox-messages/:id` | JSON Merge Patch of `read`, `starred`, `archived` (booleans; a field left out stays; `null` or any other field is `400`); answers the message as stored. STAN tool `update_inbox_message` | `inbox:write` |
| POST | `/me/inbox-messages/mark-all-read` | Mark every unread message read, archived ones too; answers `{ count }`. STAN tool `mark_all_inbox_messages_read` | `inbox:write` |
| POST | `/me/inbox-messages/:id/respond` | Answer a `pending` ask: `{ action, argsHash, text?, inputs?, linkToken? }`. `linkToken` (not a STAN tool parameter): the answer is given through a forwarded message's link, a tapped push or an email's Review link, whose `t` it is (`/inbox/<id>?t=<token>`); the decision is then recorded as `push-link` or `email-link` (a token of no send of this message to you is `404`). `action` is one of its `allowedActions`: `approve` (STAN runs the action; no `text`), `reject` (it does not; optional `text` is the reason STAN reads) or `reply` (`text` required: a question's answer, or for an approval a message instead of deciding, the action not run). `argsHash` is the message's `ask.argsHash`. An approval whose ask has `inputs` (`[{ argument, label, min, max }]`: values the user chooses, none pre-filled, such as a scale-to-zero fix's idle minutes) is approved only with `inputs` giving each one as a whole number in range, e.g. `{ "scaleToZero.idleMinutes": 30 }` (`400` otherwise, and it stays pending); an email reply cannot carry them, so its Approve opens the message in the inbox. The answer is the session's next message, as if typed in the chat. Takes an `Idempotency-Key` header (a retry with the same key and body gets the first answer). Answers the message `answered` with its `decision`. `400` malformed, an action not allowed, or a `credentials` message (entered only in the chat's secure form); `404` not yours; `409 invalid-state` already answered or superseded, `argsHash` mismatch, or the run no longer waits (then `superseded`, `run-ended`). STAN tool `respond_to_inbox_message` | `inbox:write` |
| POST | `/me/inbox-messages/:id/open-chat` | Where a message opens (Open in chat, Open run, Open review): `{ kind, stanSessionId?, agentId?, threadId?, workflowId?, governanceSubmissionId?, conversationDeleted, path }`. `kind` `stan` (a STAN session), `agent` (an agent conversation), `workflow` (a run's human request, decided in the workflow builder's run panel) or `governance` (a review, on the Reviews page) says which ids are set; `path` is the platform page. A conversation that was deleted, or none, is started again with its messages (`conversationDeleted: true` for a deleted one), and the messages that named it open the new one from then on. `404` not yours; `403` a deleted agent conversation whose agent you can no longer use. No STAN tool | `inbox:write` |

STAN sends a message with its tool `send_inbox_message` (`subject` one plain
line, `body` Markdown and complete on its own, optional `priority` `normal`
(default), `high` or `urgent`). The message is linked to the STAN session it was
sent from. STAN uses it for a result the user should see while away (what a
heartbeat watch or a scheduled task found or did), never to answer inside a chat
the user is in. There is no REST route that sends an inbox message.

```bash
# Unread messages in the inbox, and the count
curl -s "${auth[@]}" "$BASE/me/inbox-messages?unreadOnly=true" | jq '.data'
curl -s "${auth[@]}" "$BASE/me/inbox-messages/unread-count" | jq '.data.count'

# Star one and archive it
curl -s -X PATCH "${auth[@]}" -H 'Content-Type: application/json' \
  -d '{"starred":true,"archived":true}' "$BASE/me/inbox-messages/$MSG_ID" | jq '.data'

# Mark all read
curl -s -X POST "${auth[@]}" "$BASE/me/inbox-messages/mark-all-read" | jq '.data.count'

# Approve a pending approval, bound to the ask that was shown
HASH=$(curl -s "${auth[@]}" "$BASE/me/inbox-messages/$MSG_ID" | jq -r '.data.ask.argsHash')
curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' -H "Idempotency-Key: $(uuidgen)" \
  -d "{\"action\":\"approve\",\"argsHash\":\"$HASH\"}" \
  "$BASE/me/inbox-messages/$MSG_ID/respond" | jq '.data | {state, decision}'

# Open it where it is answered (its chat, a new one if that was deleted, or its run or review)
curl -s -X POST "${auth[@]}" "$BASE/me/inbox-messages/$MSG_ID/open-chat" | jq '.data | {kind, path, conversationDeleted}'
```

### 5.1 Forwarding: email and push

A user can have their Agent Inbox forwarded outside the platform on two channels, each set
on its own (Profile > Agent Inbox in the UI, `/profile?tab=inbox`; the inbox page's
**Forwarding** button opens it):

- **Email** to an address they verify by a code emailed to it. Each email comes from the
  sender by name (the agent, STAN, the workflow, the governance solution), one email chain per
  conversation, with **Review**, **Continue in chat** (Open run / Open review for workflow and
  governance messages) and **New conversation** links that need the user signed in, and a
  one-click **Unsubscribe**.
- **Push** to the phones signed in to the Strongly app (`push.devices`). No verification:
  a mode other than `off` turns it on. A push carries the sender as its title and one line
  (such as "Needs your OK: <subject>"), never the body. With no phone signed in, nothing is
  pushed (sign in to the Strongly app on the phone first). Signing a phone out (Profile >
  Integrations > Mobile App) stops its pushes.

The platform sends no text messages (SMS).

A channel works only when the platform has it set up: email needs agent mail (the install setting
`AGENT_MAIL_DOMAIN`, set when the platform is installed; Admin > Agent messaging shows its status,
read only), push the platform's push relay. Otherwise that channel's `available`
is `false` with `unavailableReason`, its settings are kept, and nothing is sent on it.
**Replying to a forwarded email answers it** (from the verified address it was sent to, DMARC
passing, one reply per email): on a pending approval a first line of only `approve` / `yes`
approves and `decline` / `reject` / `no` (`deny` for a governance review, reason required) declines,
a reason after `decline:` or on the next lines, recorded with `decision.channel` `email-reply`; any
other text is the person's next message in that STAN session or agent thread (for an approval, the
action is not run). Quoted history and signatures are left out. A credential request and a digest
are not read by reply. The person gets one email back per reply (what it did, or why not). The
agent's answer stays in the chat, unless it asks the person something: that ask is emailed in the
same thread whatever their email mode and quiet hours (not when email is `off`). An install whose
reply receiving is not set up offers no reply address (emails say to answer in the app). There is
no API for this: it is mail, not a route.

- **Modes** (each channel's `mode`, set separately), from most to least: `all` (every
  message); `approvals-and-questions` (every approval, question, credential request, workflow
  request and governance review, every agent question, and urgent updates; the default when
  an address is first verified); `urgent-only` (messages with `priority: urgent`,
  of any kind); `off`.
- **Daily digest** (a channel's `digest: true`, only with mode `all`): updates that are not
  urgent wait for one send a day on that channel at its `digestTime` (`HH:MM`, default
  `08:00`).
- **Quiet hours** (top-level `quietHours: { start, end }`, `HH:MM`, may cross midnight),
  shared by every channel: nothing but urgent messages leaves inside them; held sends are
  decided again when they end (one answered or read meanwhile is not sent).
- `timeZone` (top level, IANA, such as `Europe/London`) is the zone of the digests and the
  quiet hours, required while quiet hours or any digest are on.
- **Unsubscribe** in an email lowers the email mode so emails like it stop (an update ->
  `approvals-and-questions`, an ask -> `urgent-only`, an urgent email -> `off`), recorded as
  `email.lastChange { at, by: "unsubscribe", from, to }`.
- A message answered or settled before its email or push leaves is never sent. Each
  channel's last send refused or failed is `lastFailure { messageId, subject, at, error }`;
  the message stays in the inbox either way.

The forwarding (what every route below answers): `{ quietHours?, timeZone?, email, push }`,
where every channel has `available`, `unavailableReason?`, `mode`, `digest`, `digestTime`,
`lastChange?` (`{ at, by: unsubscribe | settings | api, from, to }`) and `lastFailure?`;
`email` also `address?` and `verified`; `push` also `devices` (`[{ installId, deviceName,
platform, registeredAt }]`).

| Method | Path | Purpose | Scope |
|---|---|---|---|
| GET | `/me/inbox-forwarding` | The forwarding. STAN tool `get_inbox_forwarding` | `inbox:read` |
| PATCH | `/me/inbox-forwarding` | JSON Merge Patch of `{ email: { mode, digest, digestTime, address }, push: { mode, digest, digestTime }, quietHours, timeZone }`: a member left out stays; `quietHours: null` removes them; `email.address: null` stops emails and forgets the address (any other value is `400`: it is set only by its code). `digest: true` with a mode other than `all` is `400`. Answers the forwarding. STAN tool `update_inbox_forwarding` | `inbox:write` |
| POST | `/me/inbox-forwarding/email-verifications` | `{ address }`: emails a code (and a Confirm link) to it from the platform's agent mail (`agents@<agent-mail domain>`); the current address stays in force until the new one is confirmed. `201 { _id, address (masked), expiresAt }`; the code works 10 minutes and 5 tries. `409 agent-mail-not-configured` when agent mail is not set up; `429 rate-limited` with `Retry-After` within a minute of the last code. STAN tool `send_inbox_forwarding_email_verification` | `credentials:write` |
| POST | `/me/inbox-forwarding/email-verifications/:id/complete` | `{ code, timeZone? }`: confirms the address; the first one starts at `approvals-and-questions`, no digest. Only the newest address verification (`404` otherwise). Every address change is noticed in the user's notifications and at their account email. Answers the forwarding. STAN tool `complete_inbox_forwarding_email_verification` | `credentials:write` |

The address routes need `credentials:write`, not `inbox:write`: where the user's
agents' messages go is account security, so an `inbox:write` key cannot redirect them. Ask
the user for the code they received; never guess or reuse one.

```bash
# Which channels are available, and how is each set?
curl -s "${auth[@]}" "$BASE/me/inbox-forwarding" | jq '.data'

# Verify an address: send the code, then confirm it with the code the user received
VER=$(curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' \
  -d '{"address":"jane@example.com"}' "$BASE/me/inbox-forwarding/email-verifications" | jq -r '.data._id')
curl -s -X POST "${auth[@]}" -H 'Content-Type: application/json' \
  -d '{"code":"123456","timeZone":"Europe/London"}' \
  "$BASE/me/inbox-forwarding/email-verifications/$VER/complete" | jq '.data.email'

# Every email with a daily digest at 08:00, pushes for approvals and questions,
# and quiet hours overnight on every channel
curl -s -X PATCH "${auth[@]}" -H 'Content-Type: application/json' \
  -d '{"email":{"mode":"all","digest":true,"digestTime":"08:00"},"push":{"mode":"approvals-and-questions"},"quietHours":{"start":"22:00","end":"07:00"},"timeZone":"Europe/London"}' \
  "$BASE/me/inbox-forwarding" | jq '.data'
```

---

### 5.2 STAN's settings and its own approval rules

Every STAN setting is on one page, Profile > Preferences: model, personality, how STAN talks
to the user (business, technical, or decided by STAN), STAN on every page, proactive
suggestions, learning, dreaming, approvals, the heartbeat (on/off, interval, repair failed tasks), and
the lists STAN keeps for the user (watches, scheduled tasks, memories, skills).
`GET /stan/settings` answers `personality`, `userType`, `approvals`, `model` (`{ id, name }`
or null), `learning`, `dreaming`, `everyPage` and `proactiveSuggestions`; `PATCH /stan/settings` takes
any of `personality`, `userType`, `approvals`, `modelId` (a model or routing group `/model`
offers; the current session switches and new ones start on it; `null` clears it, and STAN asks
for a model before it runs), `learning`, `dreaming`, `everyPage` and
`proactiveSuggestions`. `learning` (memories from the user's messages and the embedding of
each turn's tool use, part of the user's turn) is on until turned off; suggestions, dreaming and
the heartbeat are off until turned on. `dreaming`: once a day STAN reads what the user said to it and
suggests changes to its memories and the user's skills; each suggestion waits in their Agent Inbox
and changes nothing until they accept it (agents.md, `dreaming`). The heartbeat itself is `GET` / `PATCH /stan/heartbeat`.

`mcpCopilot` is STAN alongside the user's MCP clients, one setting for all of them: `off`,
`suggest` or `alongside`, `null` on `GET` until the user answers (`PATCH` takes only the three
values). Unanswered, each MCP connection is offered it once, and once more when something it
started fails. At `suggest` or `alongside`, STAN adds a watch (origin `mcp:<connection>`) of
each resource a connection first works on, and when it fails that connection's next tool
result ends with a note starting "STAN:" with the evidence (once per connection, only to
connections that touched it; `_meta["ai.strongly/stan"].notes`); the note goes to the Agent
Inbox. At `alongside` STAN then diagnoses each failure in one turn (STAN feature
`mcp-copilot`) and sends a second note: "What failed / Why / Try X or Y" with the exact tool
calls; a fix it would make itself is held for the user's OK. `off` ends offers, notes and new
watches. Over MCP the user's answer is recorded with the `update_stan_copilot` tool
(`{"mode": ...}`), which a read-only or one-project connection does not have.

STAN's own numbers, for admins (scope `stan:execute`): `GET /stan/quality?from=&to=` (ISO 8601;
the last 30 days by default) answers `{ from, to, organizations }`, each organization the caller
administers (a platform admin: every one their access reaches) with `runs` (`total`, `byStatus`),
`ratings` (`up`, `down`), `steers`, `reverts`, `failingTools` (`toolName`, `calls`, `failures`) and
`evals` (`runs`, `latest`). Counts only; spend is in the AI gateway's analytics. `403` for a
non-admin. The page is Admin > STAN quality.

A user's STAN sessions (scope `stan:execute`, the caller's own only; another user's is `404`):
`GET /stan/sessions?q=` finds sessions by name or by anything said in them; `PATCH
/stan/sessions/:id` `{ "name" }` names one; `GET /stan/sessions/:id/runs` gives each run's tokens
(`usage`) and tool calls (arguments and results redacted as recorded); `GET
/stan/sessions/:id/plans` its plans of any age; `GET /stan/sessions/:id/export` the whole session
as one document; `POST /stan/sessions/:id/clone` forks it into a new session (`201`).

STAN is not under governance policies. Each user sets STAN's own rules in Profile >
Preferences (STAN, Approvals), stored with their STAN settings and read and written
through `GET` / `PATCH /stan/settings` (field `approvals`; scope `stan:execute`; only the
fields sent change). STAN starts with no limits and no gates:

| Field | Values | Starts |
|---|---|---|
| `askBefore` | `{ effects: [delete, destructive, send, spend, write, read, access, any], tools: [names] }`: calls STAN asks about in chat (`access` = changes who can do what; `any` = every call; `undeclared` is not accepted) | none |
| `whenCannotAsk` | `refuse`, `proceed`, `wait` (the run pauses `awaiting_approval` and the inbox asks): an asking call on a run the user is not in (heartbeat, task) | `wait` |
| `autonomousDeletes` | `refuse`, `ask`, `allow`: deletes in heartbeats and tasks | `allow` |
| `subAgentDeletes` | `defer-to-parent`, `refuse`, `allow`: deletes by STAN's sub-agents | `allow` |
| `whenRulesCheckFails` | `{ refuse: [effects] }` (same effects as `askBefore`): when the user's library rules cannot be checked, these refuse and the rest run | none |
| `mayApproveHeldCalls` | `true` / `false`: STAN may answer agents' held calls and governance reviews (only where the rule or gate also allows models) | `true` |

```bash
curl -s -X PATCH "${auth[@]}" -H 'Content-Type: application/json' \
  -d '{"approvals":{"askBefore":{"effects":["delete"],"tools":[]},"autonomousDeletes":"refuse"}}' \
  "$BASE/stan/settings" | jq '.data.approvals'
```

STAN's knowledge bases are the same settings' `knowledgeBaseIds`: the user's knowledge bases
STAN reads (none until set; Profile > Preferences, Knowledge). `PATCH` sets the complete list
(`[]` detaches them all); each must be one the user may use (`404` otherwise), and STAN checks
each again on every read through `POST /library/knowledge-bases/search` and the other reader
routes (`references/agents.md` section 8).

A STAN run that holds a call reads `awaiting_approval` with `pendingApproval` (`question`,
`toolName`, `arguments`, `toolCallId`): `POST /stan/runs/:id/approve` (the next run runs the
stored call first, without the model asking again) or `POST /stan/runs/:id/reject` (scope
`stan:execute`). The user's library rules (`must-not`) still apply to STAN as configured.

## Checklist
- [ ] Auth set per `SKILL.md` (outside Strongly: `X-API-Key`; inside: injected bearer), `$BASE` chosen to match.
- [ ] Read yourself with `GET /me` first; take `organization._id` from it for the org, credit, and transaction calls.
- [ ] Self-serve on your own record: `GET`/`PATCH` `/me`, and `DELETE /me` (irreversible, caller-only).
- [ ] Treat org update, member add/remove/role, and invite/cancel as `organizations:write` and org owner/admin.
- [ ] Credits, transactions and credit grants are read by the org's owner. Allowance resets are read by the owner and org admins and applied by the owner or an org admin.
- [ ] Notifications and their single-item routes are scoped to you; ownership is enforced on `:id` read/delete.
- [ ] Register a push device with `notifications:write`; the token is deduped, so re-registering is safe.
- [ ] Inbox messages are yours only (`inbox:read`, `inbox:write`); `GET` one does not mark it read, `PATCH` `{ "read": true }` does. STAN sends them with `send_inbox_message`; no REST route sends one.
- [ ] Forwarding (`/me/inbox-forwarding`): email and push each with its own mode and digest, quiet hours and time zone shared at the top; settings with `inbox:read` / `inbox:write`; the address only by a code (`*_email_verification`, `credentials:write`); check each channel's `available` first. A reply to a forwarded email answers it (`email-reply`). No text messages.
- [ ] GitHub connection (`/me/github-connection`) needs `credentials:read` / `credentials:write`; `PUT { token }` is checked with GitHub first and the token is never answered. STAN reads GitHub only through its `*_github_*` tools, read-only.
