# Clients

Three chat clients can use the `model-router` MCP server: Claude Code, OMP and OpenCode. All three work end to end (submit, chained submit with `continue_from`, result, queue).

The server is `mcp_server.py` in the ModelRouter checkout: newline-delimited JSON-RPC on stdin/stdout, standard library only. Tools: `advise`, `submit`, `result`, `queue`, `cancel`.

Every client runs the same command, with the same two settings:

| Setting | Why |
|---|---|
| `STRATA_GATE` | Path to strata-gate (`~/.local/bin/strata-gate`), in case it isn't on the client's PATH. |
| `MODEL_ROUTER_OMP` | Path to `omp`, used only for `cloud_ok` jobs. |

The snippets below show the shape. Use absolute paths (`/home/you/...`), since not every client expands `~`. No keys are needed: omp keeps the cloud keys itself.

## Claude Code

Registered at user scope (in `~/.claude.json`):

```
claude mcp add -s user model-router \
  -e STRATA_GATE=/home/you/.local/bin/strata-gate \
  -e MODEL_ROUTER_OMP=<path to omp> \
  -- /usr/bin/python3 /home/you/ModelRouter/mcp_server.py
```

A session picks up a new server or new server code at its next start (or `/mcp` reconnect for code changes).

## OMP

Entry `model-router` in `~/.omp/agent/mcp.json`:

```json
{
  "mcpServers": {
    "model-router": {
      "command": "/usr/bin/python3",
      "args": ["/home/you/ModelRouter/mcp_server.py"],
      "env": {"STRATA_GATE": "/home/you/.local/bin/strata-gate", "MODEL_ROUTER_OMP": "<path to omp>"}
    }
  }
}
```

**OMP quirk: wrapped arguments.** OMP shows MCP tools as `xd://` devices. Its device calls sometimes put the whole JSON argument object into the first string field, e.g. `{"prompt": "{\"prompt\": \"…\", \"description\": \"…\"}"}`. The server unwraps that, but only when there is exactly one field and the inner object has the same key. The server instructions also tell OMP models: call the write tool with path `xd://<name as listed>` and one JSON argument object as content; never call a device name as a function.

OMP doesn't enforce `required` fields, so `submit` itself refuses a call without `description`.

## OpenCode

Entry `model-router` under `mcp` in `~/.config/opencode/opencode.json` (same command as OMP's, with `STRATA_GATE` set). OpenCode's own shape is a `local` server with a command array:

```json
{
  "mcp": {
    "model-router": {
      "type": "local",
      "command": ["/usr/bin/python3", "/home/you/ModelRouter/mcp_server.py"],
      "environment": {"STRATA_GATE": "/home/you/.local/bin/strata-gate", "MODEL_ROUTER_OMP": "<path to omp>"}
    }
  }
}
```

**After a model-router update, run `opencode service restart`.** OpenCode runs as a service (systemd, port 49374) that keeps the MCP servers. Restarting the terminal app does not reload them.

Other OpenCode notes:
- The service keeps one model-router server per workspace. That's normal, not a leak.
- `opencode mcp list` run from another folder prints "No MCP servers configured". Ignore it.

## From another machine

A chat on another machine reaches the queue over HTTP instead: through the **front door** (the GPU PC's queue) or the **hub** (a queue on the home server that keeps jobs while the PC is off). Each chat gets its own token. On both, files go as copies (`file_copies`), never paths. See [Hub and Other Machines](Hub-and-Other-Machines).

```
claude mcp add --transport http model-router-hub http://<hub address>:<hub port>/mcp \
  --header "Authorization: Bearer <this chat's token>"
```

## Reminders for agents

Agents tend to do side jobs themselves mid-task. A small hook reminds them of the queue at the right moment, and never blocks a tool. The files are in the repo's `hooks/` folder, one per agent (Claude Code, Codex, Antigravity, oh-my-pi, OpenCode); the README's "Reminders to use the queue" says where each one goes. Also put `hooks/model-router-first.md` in each agent's global instructions, so the rule is read at the start of every session.

What reminds them is chosen on the dashboard's **Hooks** page (top menu): tick boxes for each trigger (the first four are on by default, the rest are suggestions), which agents get reminded, and how far apart reminders come. Its **Coding** group (new code or test files, big changes, test runs, commit messages, coding subagents) fires only while the loaded model is good enough at that kind of job by AI Model Lab's scores; each box says "ready now" or "quiet now". The **Stats** page lists reminders per caller and per agent: many reminders and few jobs means a chat keeps doing side jobs itself.

## Caller names

Each job records who submitted it (`who`). It is:
1. `MODEL_ROUTER_WHO`, if set in the server's environment; else
2. the name of the folder the client started the server in (the session's working folder).

So a Claude session in `my-project` shows as `my-project`; OMP run from a scratch folder shows as `scratchpad`. The 6-open-jobs limit counts per caller name. On the CLI, `--who NAME` sets it (default: same rule).

## Strict arguments

Every tool refuses argument names it doesn't know, instead of dropping them. The error lists the names it takes, e.g.:

```
Error: unknown argument(s) continueFrom; submit takes: cloud_ok, continue_from, description, file_paths, image_paths, max_tokens, prompt, think, yesno. Call it again with those names exactly.
```

This was added after a follow-up ran without its context (a misspelt or missing `continue_from` used to be ignored silently).

## mcp-calls.log

`~/.local/state/model-router/batch/mcp-calls.log` gets one JSON line per tool call:

```json
{"t": 1765221704, "who": "runs", "tool": "submit", "keys": ["continue_from", "description", "prompt"]}
```

- It records the tool and the argument **names** only, never their values. Refused calls also carry `error`.
- It keeps about the last 1,000 calls (trimmed past 512 KB).
- Use it to see what a client really sent: e.g. whether a follow-up `submit` carried `continue_from`, and whether two submits arrived in the same second (parallel calls).

```
tail -n 20 ~/.local/state/model-router/batch/mcp-calls.log
```

## Test the server by hand

```
cd /home/you/ModelRouter
python3 mcp_server.py --list-tools
python3 mcp_server.py --call queue
python3 mcp_server.py --call result --params '{"job_id": "<id>"}'
```
