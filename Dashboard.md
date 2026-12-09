# Dashboard

A web page that shows the batch queue and who is using Strata. Source: `dashboard.py`. Standard library only. It never switches models. (The page layout may change; what it shows and the commands below stay the same.)

## Open it

| From | URL | Sign-in |
|---|---|---|
| my-pc itself | http://127.0.0.1:8170 | none |
| the tailnet | http://my-pc:8170 (or my-pc's Tailscale IP, port 8170) | once per device, with the token |

- The token is in `~/.config/model-router/dashboard-token` on my-pc (made on first run, mode 600). Read it there; never paste it into a chat, log or issue.
- After sign-in the browser keeps an HttpOnly, SameSite=Strict cookie for 30 days.
- The tailnet address is bound only if Tailscale is up when the dashboard starts. If it came up later, restart the dashboard.
- `--local-only` skips the tailnet address.

Request checks: the Host header must be one of my-pc's own names (no DNS rebinding). Actions also need a matching Origin and the custom header `X-Batch-Dashboard: 1`, and a signed-in session from the tailnet.

## Service

User service `model-router-dashboard` (unit file `systemd/model-router-dashboard.service` in the repo). Installed on my-pc 2026-12-08; starts at login.

| Do | Command | Or with systemctl |
|---|---|---|
| Start | `model-router batch service start` | `systemctl --user start model-router-dashboard` |
| Stop | `model-router batch service stop` | `systemctl --user stop model-router-dashboard` |
| Restart (after an update) | `model-router batch service restart` | `systemctl --user restart model-router-dashboard` |
| Status | `model-router batch service status` | `systemctl --user status model-router-dashboard` |
| Logs | `model-router batch service logs` | `journalctl --user -u model-router-dashboard -n 50` |
| Start at login / stop doing that | `model-router batch service enable` / `disable` | `systemctl --user enable --now …` / `disable --now …` |

First install:

```
cp systemd/model-router-dashboard.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now model-router-dashboard
```

**Stopping the dashboard doesn't stop the queue.** Jobs keep running; the dispatcher is separate.

Run a copy by hand (for testing, on another port): `python3 -I dashboard.py --port 8171 --local-only`. Don't start a second copy on 8170; it will clash with the service.

## What it shows

- **Header:** what Strata and Lemonade have loaded, and "In use by …" while anyone holds a strata-gate turn.
- **Strata activity:** who is using Strata now (any gate turn: batch jobs, AI Git Bot and other strata-relay callers, model switches), who is in line or waiting, and the last 15 turns that ended (how long each took, or why it gave up). See [Strata Gate and Activity](Strata-Gate-and-Activity).
- **Live progress** for a job running on Strata: reading the prompt (tokens read of total), thinking, or writing the answer, with tokens and speed.
- **Jobs** (tabs: waiting and running, finished, all). Each row has:
  - the one-line description (the submitter's own words; the start of the prompt, dimmer, if none was given);
  - who submitted it, its place in line, what it waits for or where it ran;
  - prompt, answer and handoff note;
  - its chain: step N, which job it continues, which jobs continue it.
- **Waiting jobs per model**, with the loaded model marked, to judge whether a switch is worth it.
- **Cloud:** the cloud order and the skip list (models skipped after 404/410/429).

It refreshes every 4 s while the tab is visible. JSON for scripts: `GET /api/state` (same sign-in rules).

## Buttons

| Job state | Buttons |
|---|---|
| waiting | **Run next**, **Up**, **Down**, **Cancel** |
| running | **Cancel** |
| finished | **Run again** (submits a copy as a new job) |

Order only matters among the jobs the loaded model can run. The terminal equivalents are `model-router batch move ID top|up|down|bottom`, `cancel ID` and `retry ID`.
