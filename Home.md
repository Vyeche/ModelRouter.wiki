# ModelRouter wiki

ModelRouter does two things on your PC:

1. **Advice.** It says which local model (Strata or Lemonade) suits a kind of job, from AI Model Lab's scores. It never switches models.
2. **Batch queue.** A chat hands over a side job, keeps working, and collects the answer later. The job waits until a model that suits it is loaded, then runs through strata-gate. With `cloud_ok`, NVIDIA (then OpenRouter free) may take it.

Chats on other machines can use it too, through a **front door** or a **hub** on an always-on home server: see [Hub and Other Machines](Hub-and-Other-Machines).

This wiki is for you and for the AI agents (Claude Code, OMP, OpenCode) that use it. The code is the truth; the [README](https://github.com/Vyeche/ModelRouter#readme) has the full command list.

## How the pieces fit

```
 Claude Code ─┐
 OMP ─────────┼─► model-router MCP ─► batch queue ─► strata-gate ─┬─► Strata   (127.0.0.1:8160)
 OpenCode ────┘   (mcp_server.py)     (batch_queue.py)   (one turn │
 terminal ───────► model-router batch …                  at a time)└─► Lemonade (guard proxy :13305)
                                            │
                                            └─ cloud_ok jobs only ─► omp -p ─► NVIDIA, then OpenRouter free

 AI Git Bot (StrataBot) ─────────► strata-relay (your PC, tailnet :8090) ─► strata-gate ─► Strata
```

- Everything that uses Strata through strata-gate waits its turn: batch jobs, AI Git Bot, `strata-ask`, model switches.
- Callers that talk to `:8160` directly skip the gate. Nothing here can see or stop them.
- Nothing here loads, unloads or switches a model. Switching stays with you.

## Pages

| Page | What it covers |
|---|---|
| [Getting Started](Getting-Started) | a fresh download without Strata: install, add a server, first job, connect a chat |
| [Batch Queue](Batch-Queue) | submit, result, list, cancel, move, retry; how jobs are matched; waiting, retries, expiry, limits, cloud, refusals |
| [Handoff Notes and Chains](Handoff-Notes-and-Chains) | handoff notes, `continue_from`, the order rule, the cloud rule, how long things are kept, examples |
| [Clients](Clients) | how Claude Code, OMP and OpenCode connect; caller names; known quirks; `mcp-calls.log` |
| [Strata Gate and Activity](Strata-Gate-and-Activity) | turns, one question at a time, "using" vs "in line", history, the AI Git Bot path |
| [Dashboard](Dashboard) | URLs, sign-in, service commands, what each part shows |
| [Hub and Other Machines](Hub-and-Other-Machines) | the front door and the hub on a home server, other machines lending their servers, the home server datasets tested on TrueNAS |
| [Troubleshooting](Troubleshooting) | symptoms and what to check |

## Where things live

| What | Where |
|---|---|
| Code | your checkout, e.g. `~/ModelRouter`. The live MCP servers and dashboard run from this checkout on `main`. |
| CLI | `model-router` (linked in `~/.local/bin`) |
| Batch job files, logs | `~/.local/state/model-router/batch/` (or `$MODEL_ROUTER_BATCH_DIR`) |
| Advice log | `~/.local/state/model-router/decisions.jsonl` |
| Rules | `policy.json` in the repo |
| strata-gate, strata-relay | A separate repo's `scripts/` (strata-gate is linked as `~/.local/bin/strata-gate`) |

## Quick start for a chat

```
queue                                   # see what's waiting and whether Strata is busy
submit  {"prompt": "...", "description": "one line: what it's for"}
result  {"job_id": "<id>", "wait_seconds": 120}
```

Terminal:

```
model-router batch submit --desc "Summarise last night's backup log" --file backup.log "List the failed datasets."
model-router batch result <id> --wait 120
```
