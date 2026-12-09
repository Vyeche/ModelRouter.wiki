# Strata gate and activity

strata-gate is the shared queue in front of the local model server. ModelRouter is a client of it; it never changes the gate. Source: a separate repo's `scripts/strata-gate` (installed as `~/.local/bin/strata-gate`; a copy lives in Public/MCP `StrataPilot/strata_gate.py`, kept in step).

## Turns

Everything that uses Strata through the gate takes a **turn**:

| Kind | Who uses it | Behaviour |
|---|---|---|
| `job` | batch jobs, `strata-ask`, strata-relay callers (AI Git Bot, PS4), StrataPilot `ask` | Many jobs can hold a turn at once (shared). |
| `switch` | model changes (`strata-model …` re-runs itself through the gate) | Blocks new jobs, waits until every running job has ended and Strata reports idle, then runs. |
| `hold` | long tests or tuning | Like switch. |

How it's built: two lock files in `$XDG_RUNTIME_DIR/strata-gate/`. A job passes the "door" lock for a moment and then holds the "room" lock shared. A switch or hold takes the door (no new job gets in) and then the room exclusively. Jobs that arrive later wait behind it, so a switch is never starved.

## One question at a time

Holding a job turn doesn't mean the model is answering you. Questions also take `$XDG_RUNTIME_DIR/strata-ask.lock`, so **only one question reaches the model at a time**, and `ask` sends only when Strata's own queue is empty.

The turn that holds `strata-ask.lock` is marked **answering** (`Turn.ask_lock`). strata-relay, `strata-gate ask` and batch Lemonade jobs use it. Batch Strata jobs go through `strata-gate ask`.

## "using" vs "in line"

`strata-gate status` gives each turn a `doing`:

| doing | Meaning |
|---|---|
| **using** | This turn holds `strata-ask.lock` (answering) — or nobody is answering and this turn is running (a switch, a hold, a plain `job` command). |
| **in line** | Holds a running turn, but someone else is answering. It waits for `strata-ask.lock`. |
| **waiting** | Hasn't got a turn yet (e.g. behind a switch). |

And an overall verdict:

| Verdict | When |
|---|---|
| `down` | Strata isn't answering. |
| `switching` | A switch or hold holds or waits for a turn. |
| `busy` | Strata reports work, or **anyone holds a turn**, even between two requests. |
| `free` | None of the above. |

```
strata-gate status
# Strata: busy, used by AI Gitbot, 1 waiting (model …, state …, queued 0)
#   using    job    AI Gitbot  (12s)  …
#   in line  job    my-project (batch)  (5s)  …
```

The same summary shows elsewhere:
- `model-router batch list` and the MCP `queue` tool start with one line: "Strata: busy, used by …; in line: … Jobs here wait their turn." (or "Strata: free, nobody using it.").
- The dashboard header shows "In use by …", and the **Strata activity** box lists using / in line / recent turns. See [Dashboard](Dashboard).
- A batch job row says when it's in line, e.g. "In line for Strata, behind AI Gitbot".

## History

When a turn ends, one JSON line goes to `$XDG_RUNTIME_DIR/strata-gate/history.jsonl`: who, kind, reason, command (trimmed), queued/started/ended times, and outcome (`done`, `gave up: …`, `error: …`). Only the last 200 turns are kept. It is in the runtime folder, so a **reboot clears it**. The dashboard shows the last 15.

## AI Git Bot path (StrataBot)

```
Gitea PR (StrataBot requested as reviewer, or "@StrataBot" in a comment)
  → ai-git-bot container on TrueNAS (Portainer), Gitea account StrataBot
  → strata-relay on my-pc (tailnet address, port 8090; OpenAI-compatible /v1/chat/completions)
  → strata-gate job turn ("AI Gitbot") → Strata
```

- It does **not** use the batch queue, so it never shows as a batch job. It shows in `strata-gate status`, the dashboard's Strata activity box, and the `queue` Strata line.
- It waits its turn like everyone. In a test on 2026-12-08 the bot held Strata 16–17 s; a batch job submitted meanwhile showed "in line" and got Strata the second the bot was done.
- strata-relay: each caller has its own token (only a hash is stored on my-pc); only listed tailnet addresses are allowed; `max_tokens` capped (4000 on /v1); a /v1 call waits up to 300 s for a turn, then gets 503 (never a hang). There is no route that switches or stops models.
- The bot reviews only when StrataBot is a requested reviewer or is @mentioned. New PRs and pushes don't trigger it. The repo needs StrataBot as a collaborator before it can be requested.
- **Treat its reviews as a quick sanity pass, not a real review.** Local models found at most 3 of 10 real bugs; use Claude (or CodeRabbit) for real reviews.

The PS4 session uses the same relay (`POST /ask`, waits up to 120 s).

## What isn't covered

- **Direct calls to Strata (`127.0.0.1:8160`, or `:8080` for servers started by hand) skip the gate.** They don't show in status or history, and they don't wait for anyone. A switch still waits until Strata itself reports nothing generating or queued, so it won't cut them off, but batch jobs and relay callers can overlap with them.
- Lemonade calls that don't go through the gate are not tracked either. Lemonade can't load while Strata has a model (the guard proxy on `:13305` answers 503).
