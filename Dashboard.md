# Dashboard

The page is titled **Model Router**. A web page that shows the batch queue and who is using Strata. Source: `dashboard.py`. Standard library only. It never switches models.

The pictures here use made-up jobs.

![The Queue page: Activity, This PC and Limits in a row on top, the jobs below](images/queue.png)

## Open it

| From | URL | Sign-in |
|---|---|---|
| your PC itself | http://127.0.0.1:8170 | none |
| the tailnet | http://your-pc:8170 (or your PC's Tailscale IP, port 8170) | once per device, with the token |

- The token is in `~/.config/model-router/dashboard-token` on your PC (made on first run, mode 600). Read it there; never paste it into a chat, log or issue.
- After sign-in the browser keeps an HttpOnly, SameSite=Strict cookie for 30 days.
- The tailnet address is bound only if Tailscale is up when the dashboard starts. If it came up later, restart the dashboard.
- `--local-only` skips the tailnet address.
- The hub's dashboard on a home server asks everyone to sign in, with the hub's own `dashboard-token` file. See [Hub and Other Machines](Hub-and-Other-Machines).

Request checks: the Host header must be one of your PC's own names (no DNS rebinding). Actions also need a matching Origin and the custom header `X-Batch-Dashboard: 1`, and a signed-in session from the tailnet.

## Service

User service `model-router-dashboard` (unit file `systemd/model-router-dashboard.service` in the repo). Once enabled, it starts at login.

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
sed "s|%h/ModelRouter|$PWD|" systemd/model-router-dashboard.service > ~/.config/systemd/user/model-router-dashboard.service
systemctl --user daemon-reload
systemctl --user enable --now model-router-dashboard
```

**Stopping the dashboard doesn't stop the queue.** Jobs keep running; the dispatcher is separate.

Run a copy by hand (for testing, on another port): `python3 -I dashboard.py --port 8171 --local-only`. Don't start a second copy on 8170; it will clash with the service.

## What it shows

- **Which dashboard:** a badge by the title says **This PC** on a PC's own dashboard and **Hub server** on the hub's (see [Hub and Other Machines](Hub-and-Other-Machines)). The browser tab's name says the same.
- **Servers page:** four big numbers (servers on, jobs working, waiting, done in 24 hours), this machine's last hour as four charts (processor, memory, graphics memory, graphics card), then a card for each server: a light and a word for its state, its model, the others it has, and its jobs per hour over a day. The Ollama box and added servers also show whether they answered in the last hour. The Strata maintenance switch is at the bottom. On the hub, each machine that dials in has a card too, with when it was last seen. See [The Servers page](#the-servers-page).
- **Queue tab count:** the Queue tab shows how many jobs are waiting or running, on every view.
- **Marks:** on the Stats page: good, mixed and poor for the chosen range, the reasons given, and each model by kind of job. A model held back by poor marks shows there whatever range is picked.
- **Header:** what Strata, Lemonade, the Ollama box and cloud have loaded, plus chips for added servers and a **Local only** switch. While anyone holds a strata-gate turn, it shows "In use by …". **Spare servers** is off by default; when on, added local servers can help run chat and code jobs.
- **Activity:** a tab for each server you have, with a status light, its state in words and its last hour as a chart. Strata's tab shows everyone who used it through the gate (batch jobs, relay callers, model switches), who is in line, and the recent turns. The other tabs can only show this queue's own jobs, and say so. See [Strata Gate and Activity](Strata-Gate-and-Activity).
- **This PC:** memory, graphics memory, processor and graphics card right now. **Limits** is beside it: the main three, with the rest one press away. **Fold** shrinks the whole row to one line, and the browser remembers that.
- **Sounds** (top right, off by default, kept for that browser): a soft note when a job finishes, another for a failed one, and a chime when the queue is empty. Browsers stay silent until you have clicked the page once.
- **Live progress:** jobs running on Strata, in the cloud, and on added servers show what they are doing (reading the prompt, thinking, or writing), with tokens and speed.
- **Jobs** (tabs: waiting and running, finished, all). Each row has a bold **Local** (green) or **Cloud** (orange) label, and:
  - the one-line description (the submitter's own words; the start of the prompt, dimmer, if none was given);
  - who submitted it, its place in line, what it waits for or where it ran;
  - prompt, answer and handoff note;
  - its chain: step N, which job it continues, which jobs continue it.
- **Waiting jobs per model**, with the loaded model marked, to judge whether a switch is worth it.
- **Limits and cloud:** queue limits, the cloud order and skip list (models skipped after 404/410/429).
- **Hooks:** what makes agents' hooks remind them of the queue, which agents and how often, including coding reminders that fire only while a model good at that job is loaded. Not on the hub's dashboard: reminders follow each machine's own settings.
- **Settings:** local model orders, added servers and a Providers list for servers the queue can use. Use **Add a server** to add one. Added servers appear as chips and in the Chat, Code and Default local model orders. On the hub's dashboard, Strata and Lemonade show as reached through the GPU PC: change their addresses on the PC's own dashboard.

It refreshes every 4 s while the tab is visible, and about every 16 s in the background. JSON for scripts: `GET /api/state` (same sign-in rules).

On a phone the server tabs are dots, and a swipe goes to the next one:

![The Queue page on a phone](images/queue-phone.png)

![The Stats page](images/stats.png)

## The Servers page

![The Servers page: this PC's last hour as charts, then a card for each server](images/servers.png)

| Light | Meaning |
|---|---|
| green | ready |
| orange, pulsing | working on a job |
| red diamond | not answering |
| hollow ring | off |

- The last hour is kept in memory only, so it starts empty after the dashboard restarts.
- For it, the dashboard asks each added server that is switched on for its model list about every two minutes. It never loads a model. A server that is switched off is never asked.
- "More models on it" lists what else the server has. LM Studio also says which are loaded. For a server that doesn't say, the page doesn't guess. Strata's and Lemonade's are the ones with test scores on this machine.

On a phone:

![The Servers page on a phone](images/servers-phone.png)

## Buttons

| Job state | Buttons |
|---|---|
| waiting | **Run next**, **Up**, **Down**, **Cancel** |
| running | **Cancel** |
| finished | **Run again** (submits a copy as a new job) |

Order only matters among the jobs the loaded model can run. The terminal equivalents are `model-router batch move ID top|up|down|bottom`, `cancel ID` and `retry ID`.

**Local only** prevents jobs from going to the cloud, whatever their `cloud_ok` setting; jobs that need the cloud wait until it is turned off. A cloud call already underway finishes, but sends nothing more afterward.

Added servers can show live thinking or writing progress, with tokens so far and speed. Their models appear in the local order; the **Spare servers** switch controls whether they help with chat and code jobs.

**Job size on added servers.** The Providers list shows the context each server's model is loaded with. A job bigger than that is never offered to it; it runs on another model instead. See [Getting Started](Getting-Started).

## Finding jobs

Under the tabs on the Queue view:

- **Search**: finds jobs by model, where they ran, kind of job, caller, description, id, or words in the prompt and answer. Every word typed must be in the job.
- **Model type**: This PC, Ollama box, Added server or Cloud.
- **Model** and **Kind**: one model by name, or one kind of job.
- **From** and **Status**, as before.

A line above the list says how many jobs match. The tab counts follow the filter and the page address keeps it, so a search can be bookmarked.

## Limits: the routing switches

- **Learn from marks** (on): poorly marked helper models stop getting the kind of job they do badly.
- **Past this PC on poor marks** (off): the same for this PC's model, for jobs that already allow the cloud.
- **Second look** (on): the model on this PC checks helper answers for "on task and complete".
- **Redo failed answers** (off): a draft that fails the second look is done again by a stronger model.
