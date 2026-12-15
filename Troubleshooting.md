# Troubleshooting

Symptom → what to check. Read-only checks first. Don't restart Strata, Lemonade or strata-relay to "fix" a queue: they're shared, and the queue recovers by itself.

Useful read-only commands:

```
model-router batch list                      # jobs, what each waits for, Strata line at the top
model-router batch result <id>               # one job: status, "Waiting for …", "Last try: …", error
model-router status                          # what Strata and Lemonade have loaded
strata-gate status                           # who holds a gate turn: using / in line / waiting
tail -n 20 ~/.local/state/model-router/batch/mcp-calls.log
```

## A job is stuck "waiting"

1. `model-router batch result <id>` and read "Waiting for …":
   - **"one of: …"** — the job needs one of those models; something else is loaded. It waits (up to 12 h) until you load one. Nothing here switches. With `cloud_ok` it goes to the cloud after 5 min.
   - **"any loaded model"** — check `model-router status`: is anything loaded at all? Is Strata `down`?
   - **"nothing local fits"** — only the cloud can take it (`cloud_ok`).
   - **"earlier job <id> to finish" / "…'s handoff note"** — it's a follow-up. Check that job.
2. "Last try: …" says why the last attempt went back to waiting (server down, switch in progress, guard 503, different model loaded, another question being answered). The pause doubles from 30 s to 10 min, so a job can sit a few minutes after the cause is gone.
3. `strata-gate status`: someone else may be using Strata (a long AI Git Bot review, a hold, a switch). The job waits its turn.
4. Is the dispatcher running? Any `submit`, `result` or `list` restarts it if it died. Running `model-router batch list` once is enough.

## "Strata: busy, used by …"

Not an error. Someone holds a strata-gate turn (a batch job, AI Git Bot, `strata-ask`, a switch). Batch jobs wait their turn. "busy" also shows between two requests of the same caller. If it stays busy for a long time with the same name, look at `strata-gate status` (seconds held) and ask whoever runs that caller; don't kill other people's processes.

## A follow-up didn't continue the chain

Symptom: step 2 answered as if it had no context ("which causes do you mean?").

1. `model-router batch result <step2 id>`: does it show "[step 2 of chain …: continues job …]"? If not, it was submitted **without** `continue_from`.
2. `mcp-calls.log`: find the step-2 `submit`. Does `keys` include `continue_from`? Did both submits arrive in the same second? That means the client sent them in parallel before step 1 had an id.
3. Fix: submit step 1, wait for its id, then submit step 2 with `continue_from` set to that id. See [Handoff Notes and Chains](Handoff-Notes-and-Chains).
4. An "unknown argument(s)" error means a misspelt name (e.g. `continueFrom`). Use the names the error lists.

## Follow-up failed: "earlier job … failed/expired/cancelled"

The job it continued ended badly, so there was nothing to continue from. Fix or rerun step 1 (`model-router batch retry <id>`), then submit the follow-up again with the new id.

## Follow-up refused: "submitted without cloud_ok"

The earlier job was local-only, so its content can't go to the cloud through a chain. Submit the follow-up without `cloud_ok`.

## Nothing in mcp-calls.log

- The file is in the batch folder: `~/.local/state/model-router/batch/mcp-calls.log` (or `$MODEL_ROUTER_BATCH_DIR`). If the client sets `MODEL_ROUTER_BATCH_DIR`, it's there instead.
- The client may run an old copy of the server, from before the log existed. Restart the client: Claude Code and OMP at their next session start; OpenCode needs `opencode service restart`.
- The client may not have the server at all. Check its config (see [Clients](Clients)).

## A fix or a new tool doesn't show up in a chat

A chat's connector keeps the code it started with. After an update its replies end with "Model Router was updated after this chat connected". Reconnect the connector (Claude Code: `/mcp`). Until then `model-router batch …` in a terminal runs the new code. Seen in practice: follow-ups sent through an old connector didn't get the earlier job's files; the same follow-up from a terminal did.

## OpenCode doesn't see new model-router code

Run `opencode service restart`. The OpenCode service keeps its MCP servers; restarting the terminal app doesn't reload them. `opencode mcp list` from another folder saying "No MCP servers configured" is not the problem; ignore it.

## "unknown argument(s) …"

The client sent a name the tool doesn't take. Call again with the names in the error. For OMP, call the device with one JSON object as content (see [Clients](Clients)).

## "add a description …"

MCP `submit` needs `description`: one line in your own words saying what the job is for.

## "… already has 6 unfinished jobs"

Per-caller limit. Collect (`result`) or cancel some first. The caller name is the session folder or `MODEL_ROUTER_WHO`.

## Job "refused": not run, do it with Claude

The prompt looked like a code review. Local models are too weak at reviews. If it isn't a review (e.g. "summarise this diff"), reword it without review/audit wording.

## Job failed: "the model returned an empty answer"

Thinking probably used the whole budget. Resubmit with a larger `max_tokens`, or with `think` on.

## Cloud job keeps waiting

`result` shows "cloud unavailable (…)" in "Last try". All cloud models failed or are skipped (see the dashboard's skip list, or `cloud-skip.json` in the batch folder). It tries again after 10 min to 6 h; a local model may still take it meanwhile.

## StrataBot didn't review a PR

1. It reviews only when **StrataBot is a requested reviewer** or someone writes **@StrataBot** in a comment. New PRs and pushes don't trigger it.
2. The repo needs StrataBot as a **collaborator**, otherwise it can't be requested.
3. Strata must be up. Check `strata-gate status` on your PC: is Strata `down` or `switching`? A /v1 call waits up to 300 s for a turn, then gets 503.
4. The `ai-git-bot` container must be running. Check its logs read-only. Restart it only if you run it.
5. Batch jobs never show its work. Look at the **Strata** tab of the dashboard's Activity box or `strata-gate status` for "AI Gitbot".

## Dashboard won't open or sign-in loops

- On your PC use http://127.0.0.1:8170 (no sign-in). `model-router batch service status` / `logs`.
- From the tailnet: the dashboard binds the tailnet address only if Tailscale was up when it started. `model-router batch service restart` (it doesn't affect jobs).
- Sign-in: the token is in `~/.config/model-router/dashboard-token` on your PC. Test sign-in in a real browser, not only curl (browsers send Origin/Referer differently).
- "Address in use" in the logs: another copy is on port 8170. Stop only that copy, by its own PID.

## A job overlapped with someone else's Strata use

Something called Strata directly on `:8160` without strata-gate. The gate can't see or stop those calls. See [Strata Gate and Activity](Strata-Gate-and-Activity).

## Hub: another machine's server never gets a job

- **Spare servers** must be on twice: on that machine's own dashboard, and on the hub's. The hub's switch lets it use added servers at all.
- The machine's worker must be running and connected: its log says `worker: hub at …`. The hub's Servers page shows the machine and when it was last seen.
- A job goes there only when it names the server (`prov-<server>@<machine>/<model>`), or when nothing local has started it within 60 seconds. Code reviews, tools jobs and images never go there.

## Hub: "model 'prov-…@…' isn't set up here"

- Check the name: `prov-<server id>@<machine>/<model>`, with the model exactly as that server lists it.
- The machine must have reported in the last few minutes. If it was just started, wait for its first report.
- Older hub code only knew its own saved servers here; update the hub's code.

## "that is Lemonade's address, already set up as a built-in server"

An added server at `127.0.0.1:13305` clashes with Model Router's own Lemonade. If that machine's Lemonade should lend itself to the hub, add it at the machine's tailnet address instead.

## Test says "connection refused"

The address was reached, but nothing listens there. Tailscale isn't blocking it: the machine turned the connection away.

- Many servers listen only on `127.0.0.1` of their own machine. Strata does. From the same PC, use `http://127.0.0.1:<port>/v1`; the message suggests it when the address is this PC's own.
- From another machine (or the hub), the server must listen on that address or on `0.0.0.0`.
- The hub never needs Strata's or Lemonade's address: the GPU PC dials in and runs those jobs itself.

## Hub: can't sign in to its dashboard

- The token is the hub's own `dashboard-token`, in its secrets folder on the home server. Only the hub's user and root can read it: read it in the home server shell as root, or in the dashboard container's console.
- The dashboard answers only on the addresses in `MR_DASH_HOSTS`. Open it by exactly that address and port.
- The badge by the title tells the two dashboards apart: **Hub server** or **This PC**.
