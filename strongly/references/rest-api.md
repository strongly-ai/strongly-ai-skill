# The REST API: rights and safe retries

`SKILL.md` has the host, the API key, the scopes and the response envelope. This
page has who may do what in full, and how to send a request again without doing
the thing twice.

## Who may do what

One policy on every resource: its owner does everything; an
`editor` changes its content (and starts, stops, deploys it) but never deletes,
shares, publishes or hands it over; an admin governs what they reach (reads,
starts, stops, deploys, reviews, changes sharing, reassigns the owner, deletes)
but changes another person's content only when they own it or were added as an
`editor`. A call outside the user's rights on a resource they can see answers
`403` with the reason (say so and name who can do it: the owner, or an admin for
governance); on one they cannot see, `404`. An admin who must change someone
else's content is added as an `editor` first (`POST …/:id/permissions/members`),
which shows on the resource's sharing.

## `Idempotency-Key`

A `POST` that creates something, starts work or has a one-off
side effect takes an optional `Idempotency-Key: <uuid>` you generate before the
first attempt; resend with the SAME key when the connection drops. Same key and
body within 24 h (per caller and route): the first answer again, with
`Idempotent-Replayed: true`, nothing done twice. Same key, other body: `422
idempotency-key-reused` (never retry; new key). First request still running:
`409 idempotency-key-in-use` with `Retry-After`: wait, resend with the same key.
Only a 2xx binds the key (after an error the same key runs again, except that a
workspace or workflow `execute` answers the execution or run the key already
started); a `202` carries `Location`. Ignored on start/stop/restart of an existing workload, read-like POSTs
(search, validate, predict) and AI Gateway inference, and never used on
GET/PUT/PATCH/DELETE. The Python SDK sends a fresh key on every POST and reuses it
on its retries.
