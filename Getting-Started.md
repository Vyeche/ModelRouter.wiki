# Getting Started

This page is for a fresh download of Model Router on a machine that does **not** have Strata or `strata-gate`.

## 1. What you need

You need:

- Python 3.
- No Python packages. Model Router uses the standard library only.
- One of these:
  - LM Studio, or another OpenAI-compatible server on this PC, the home network, or Tailscale.
  - A phone running a local model, if it is reachable as an OpenAI-compatible server.
  - An Ollama box.
  - A cloud model set up as the README describes.

A fresh install works without Strata. Jobs can run on added servers, an Ollama box, and the cloud.

## 2. What works without Strata

| Feature | Without Strata | Notes |
|---|---:|---|
| Dashboard | Works | Start it from the checkout. |
| Added OpenAI-compatible servers | Works | Use **Spare servers**. |
| Ollama box | Works | Set `ollama_url` if you have one. |
| Cloud jobs | Works only with `cloud_ok` | Set up cloud models first. |
| Local / Cloud labels | Works | Each job row shows **Local** or **Cloud**. |
| Live progress on added servers | Works | Shows thinking or writing, tokens, and speed. |
| Strata jobs | Does not work | Needs Strata and `strata-gate`. |
| Strata's tab in the Activity box | Not shown | Needs Strata. Every server you do have gets its own tab. |
| Lemonade turns | Does not work | The turn puts Strata’s model back. |
| Read-only tools jobs | Does not work | Tools are Strata only. |

## 3. Install and start the dashboard

From your checkout, run the tests:

```sh
python3 -W ignore -I -m unittest discover -s tests
```

Copy `config.example.json` to `~/.config/model-router/config.json` and set mode 600. (see the README)

Put a `model-router` command on your PATH, for example a link in `~/.local/bin` to `model_router.py`. (see the README)

Start the dashboard directly:

```sh
model-router batch dashboard
```

Or:

```sh
python3 -I dashboard.py
```

It serves on port 8170.

On this PC, open:

```text
http://127.0.0.1:8170
```

To install the dashboard as a user service, use the README commands:

```sh
sed "s|%h/ModelRouter|$PWD|" systemd/model-router-dashboard.service > ~/.config/systemd/user/model-router-dashboard.service
systemctl --user daemon-reload
systemctl --user enable --now model-router-dashboard
```

Service commands:

| Do | Command |
|---|---|
| Start | `model-router batch service start` |
| Stop | `model-router batch service stop` |
| Restart | `model-router batch service restart` |
| Status | `model-router batch service status` |
| Logs | `model-router batch service logs` |
| Start at login | `model-router batch service enable` |
| Stop starting at login | `model-router batch service disable` |

## 4. Add LM Studio or a phone model

Open the dashboard.

Go to **Settings**, then **Providers**.

Use **Add a provider** for an OpenAI-style server.

You can add:

- LM Studio.
- A phone running a local model.
- Another OpenAI-compatible server.

Enter:

- A name.
- The base URL.
- An optional API key.
- The models to use.

Use **Test** to list models.

Example base URL from the README:

```text
http://192.168.1.50:1234/v1
```

An address on this PC, the home network, or Tailscale is local. Any other address is cloud, must use https, and only gets jobs that allow the cloud.

After adding the server:

1. Choose which model to use.
2. Turn on **Spare servers** in the top bar.

With **Spare servers** on, added local servers can take chat and code jobs.

They do not get:

- Code reviews.
- Tools jobs.
- Jobs in a chain that used tools.
- Images.

## 5. Send your first job

### From an MCP client

Connect your MCP client to `mcp_server.py` with the name `model-router`.

Use the MCP tools shown in the README:

- `submit`
- `result`
- `rate`
- `queue`
- `cancel`
- `advise`

Submit a job with a prompt and a description. Then collect the answer with `result`. (see the README)

### From the terminal

Submit a job:

```sh
model-router batch submit --desc "what it's for" "prompt"
```

Collect the answer:

```sh
model-router batch result ID --wait 120
```

List jobs:

```sh
model-router batch list
```

If you have set up cloud models and the job may use the cloud, add `--cloud-ok`:

```sh
model-router batch submit --desc "what it's for" --cloud-ok "prompt"
```

## 6. Watch it on the dashboard

Open the dashboard. Each job row that has started shows a bold word before the model's name:

- **Local** in green: the job stayed on this PC or your network.
- **Cloud** in orange: a cloud model answered it.

A job running on an added server shows what it is doing (thinking or writing), tokens so far and tokens a second.

**Job size.** An added server's model is loaded with a fixed context window. LM Studio's default is small. The
queue asks the server for it once a minute, never offers it a job that is too big, and tells the sender the limit
("LM Studio: jobs up to about 6,400 tokens") in each `submit` reply and in `queue`. To take bigger jobs, load the
model with more context in LM Studio. The Providers list shows the size.

**Marks.** Once you have checked an answer, mark it from 1 (useless) to 10 (used as it was):

```sh
model-router batch rate ID 8
```

MCP clients have a `rate` tool for the same. `model-router batch field-stats` shows how each model did.

## 7. Where your settings live

| What | Where |
|---|---|
| Your settings (addresses, paths, keys) | `~/.config/model-router/config.json`, or the file `MODEL_ROUTER_CONFIG` names |
| The keys it understands | `config.example.json` in the repo |
| Jobs and queue settings | `~/.local/state/model-router/batch/` |

Keep private details out of the repo: never commit an address, hostname, email, token or home path. Prompts and
answers in the queue can be private too; don't paste them into issues.

## 8. If something goes wrong

- **A job waits and nothing takes it.** Open the job on the dashboard: "waiting for" says why. With no Strata,
  check that **Spare servers** is on and the server has a model chosen.
- **"Too big for the model it has loaded".** Load the model with more context, or send smaller jobs.
- **"The model returned an empty answer".** A thinking model used its whole budget. Send it with a larger
  `max_tokens`, or with thinking off.
- **The answer stops mid-sentence.** It ran out of `max_tokens`. Send it again with a larger one.
- **A code review is refused.** Reviews never run on a local model. Send it with `--cloud-ok` if the code may
  leave this PC.

More: [Troubleshooting](Troubleshooting).
