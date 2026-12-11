# Batch queue

One queue for side jobs on your PC. A chat submits a job, gets an id at once, keeps working, and collects the answer later. Source: `batch_queue.py` (its module docstring has the rules).

Good jobs: drafts, summarising a long log or file, filtering many small items, narrow yes/no image checks. Check what comes back. Not for: code reviews (refused), security calls, anything where one wrong answer is costly.

## Commands

| Do | MCP tool (`model-router`) | Terminal |
|---|---|---|
| Submit | `submit` `{"prompt", "description", …}` | `model-router batch submit --desc "…" "prompt"` |
| Check / collect | `result` `{"job_id", "wait_seconds"}` (0–600) | `model-router batch result ID [--wait 120]` |
| List | `queue` `{"who"}` (optional) | `model-router batch list [--who NAME]` |
| Cancel | `cancel` `{"job_id"}` | `model-router batch cancel ID` |
| Reorder a waiting job | (not in MCP; dashboard buttons) | `model-router batch move ID top\|up\|down\|bottom` |
| Run a finished job again | (not in MCP; dashboard "Run again") | `model-router batch retry ID` |

`submit` options (MCP name / CLI flag):

| MCP | CLI | Meaning |
|---|---|---|
| `prompt` | positional | The job. Self-contained: the model can't see your chat. |
| `description` | `--desc` | One line: what the job is for. **Required in MCP.** On the CLI the start of the prompt stands in. |
| `yesno` | `--yesno` | Answer yes/no plus one short line. No handoff note. |
| `think` | `--think` | Thinking on (slower, for harder jobs). |
| `file_paths` | `--file F` (repeat) | Local text files to include. |
| `image_paths` | `--image F` (repeat) | Local images. Never sent to the cloud. |
| `max_tokens` | `--max-tokens N` | Answer length cap (MCP: 1–32000). |
| `cloud_ok` | `--cloud-ok` | NVIDIA/OpenRouter may take it. The prompt and files leave this PC. Default off. |
| `continue_from` | `--continue-from ID` | Follow-up to an earlier job. See [Handoff Notes and Chains](Handoff-Notes-and-Chains). |
| (none) | `--who NAME` | Caller name. MCP uses the session's folder or `MODEL_ROUTER_WHO`. |

The MCP server refuses argument names it doesn't know (see [Clients](Clients)).

CLI exit codes: `submit` 0 = queued (id on stdout), 3 = not queued (refused or failed; reason printed). `result` 0 = done, 2 = still waiting or running, 1 = failed, expired, cancelled or refused.

## Matching a job to a model

1. The router guesses the task from the prompt with plain rules (no model call): image → vision, about 64K tokens or more → long, review wording → review, proof/maths/"why" → reasoning, code words → code. Otherwise no guess.
2. **Review** → refused at once (status `refused`): local models found at most 3 of 10 real bugs. Use Claude.
3. **A guessed task** waits for a local model whose AI Model Lab score is within the `good_enough` margin of the best (`policy.json`: code 3, reasoning 1, vision 1, long 0). If the matched model needs thinking for that score, thinking is turned on for Strata.
4. **No guess** (most drafts and summaries) → any loaded local model takes it.
5. **No tested local model fits** (for example input over 128K) → the job fails at submit, unless `cloud_ok` is set and it has no images.

`queue` shows what each job is waiting for and how many jobs wait per model, so you can judge whether a switch is worth it.

## How jobs run

- One dispatcher process per machine. It starts by itself on `submit`, `result` or `queue`/`list` when jobs wait, and exits when nothing waits or runs. After a logout or reboot it restarts on the next of those commands.
- **Local jobs run one at a time**, in queue order (oldest first, unless moved), among the jobs the loaded model can run.
- Each job runs in its own worker process, so `cancel` stops only that job.
- **Strata jobs** take a strata-gate turn, like `strata-ask`, and go to whatever Strata has loaded (checked just before).
- **Lemonade jobs** take a strata-gate turn too, re-read Lemonade's health just before sending, name the exact loaded model (any other name would make Lemonade load it), and go to the guard port `:13305`, which refuses while Strata has a model.
- **It never loads, unloads or switches a model.**

## Waiting, retries, expiry

| Situation | What happens |
|---|---|
| Server down, switch or hold running, guard 503, different model loaded now, gate busy | Back to `waiting` (not failed). Pause doubles from 30 s up to 10 min (`MODEL_ROUTER_RETRY_S`). `result` shows "Last try: …". |
| One gate try | Waits up to 600 s for a turn, then back to waiting. |
| Worker process died (logout, reboot) | Back to waiting. After 6 deaths the job fails. |
| Waited 12 h (`MODEL_ROUTER_BATCH_MAX_WAIT`) | `expired`. |
| Model returned an empty answer | `failed` with a clear message (thinking may have used the budget: raise `max_tokens` or turn think on). |

## Cloud overflow (`cloud_ok` only)

- Only jobs submitted with `cloud_ok`, and never jobs with images.
- Goes to the cloud when no local model fits it, or after 5 minutes (`MODEL_ROUTER_CLOUD_AFTER`, 300 s) without a local turn. At most 2 cloud jobs run at once.
- Runs `omp -p` with no tools, no session, no extensions, no project files, in a temp folder. omp keeps the keys. Every `@` gets a zero-width space after it, so omp can't attach `@/path` files.
- Order (`policy.json` → `cloud.default`), each tried until one answers (300 s each, `MODEL_ROUTER_CLOUD_TIMEOUT`):
  1. `nvidia/nvidia/nemotron-3-ultra-550b-a55b`
  2. `nvidia/moonshotai/kimi-k3.1-pro`
  3. `nvidia/nvidia/nemotron-3-nano-omni-30b-a3b-reasoning`
  4. `openrouter/nvidia/nemotron-3-ultra-550b-a55b:free` (may log prompts, so last)
- A model answering 404/410 is skipped for a day; 429 until its retry time (else 1 h). Skips are in `cloud-skip.json` in the batch folder and on the dashboard.
- If every model fails, the job goes back to waiting (a local model may still take it) and tries the cloud again after 10 min to 6 h.
- OpenCode Zen's free models only work inside OpenCode's editor, so they are not used.

## Limits and refusals

- 6 unfinished jobs per caller. Collect some before submitting more.
- Refused or failed at submit: code review; empty prompt; missing file; no local model fits (without `cloud_ok`); `continue_from` pointing at a job that doesn't exist or already failed/expired/was cancelled; `cloud_ok` on a follow-up of a job that didn't have it; MCP `submit` without `description`.
- `retry` refuses jobs that haven't finished, and refused jobs.

## Sizes, marks and real-world numbers

- **How big a job fits.** `submit` and `queue` say how much each added server can take ("jobs up to about N tokens"), from the context its model is loaded with. A job too big for a server is never offered to it.
- **Marks.** Once you have checked an answer, mark it from 1 (useless) to 10 (used as it was): `model-router batch rate ID 8 --reason correct` (MCP tool `rate`). Reasons are fixed words, never free text; give up to three joined with commas (`--reason cut_off,partly`). `not_verified` is for an answer that looked right but couldn't be confirmed. Mark only what you checked.
- **Routing learns from marks.** A helper model (the Ollama box, a spare server) that averages under 4 of 10 on one kind of job, over at least 5 marks in 30 days, stops getting that kind of job while another model can take it. A job that has waited 15 minutes may go to it anyway. A notice says when it starts; "Learn from marks" under Limits turns it off. Marks never make a model fit a job and never touch Strata, Lemonade, the cloud order or a model you named.
- **How hard a job looks.** Each job gets a level: easy, normal or hard. It is a guess from plain rules (input size, the kind of job, wording such as "audit" or "reword", several parts); no model is called. Name it yourself with `difficulty` in `submit` or `--difficulty` in the terminal. The reply and `result` show the level and why.
- **Marks per level.** Marks are also counted per level, so a helper that is fine at easy chat jobs but poor at hard ones is held back only from the hard ones. With **Past this PC on poor marks** on (Limits; off at first), jobs that already have `cloud_ok` go straight to the cloud when the model loaded on this PC has 5 or more marks averaging under 4 for that kind of job at that level. Jobs without `cloud_ok`, with images or tools, or with a named model are never moved, and after 15 minutes without a cloud answer the job comes back to this PC.
- **A second look at helper answers.** When the Ollama box or an added server answers, the queue runs free checks (a refusal, "no file was provided", the same line over and over, a yes/no job with no yes or no), then asks the model on this PC one short question: does this answer do the job, and is it complete? It never asks whether the answer is correct. A fail is shown with the result. With **Redo failed answers** on (Limits; off at first), a failed draft goes back for a stronger model: this PC first, the cloud only with `cloud_ok`. If none takes it in 10 minutes, the first draft is kept and says so. Without strata-gate, or when Strata is busy for 20 seconds, the answer simply stands.
- **Two models on one job.** `combine` in `submit` (`--combine` in the terminal) makes two jobs: one model writes a first draft, then a different model checks it against the task and writes the final answer. Collect the second job. Each step goes only where the job would be allowed anyway (the cloud only with `cloud_ok`) and counts against your limit. If no other model is free within 10 minutes, the same model checks its own draft. Not with tools, yes/no jobs or a named model.
- **Early numbers.** These rules rest on one day of use (about 100 marked answers). The two switches that move jobs start off; `field-stats` keeps the counts (`by_difficulty`, `looks`) so you can judge them on your own jobs.
- **One call for answer and note.** A `result` that waits also holds on for the handoff note (up to a minute after the answer).
- **Numbers per model.** `model-router batch field-stats` prints, for each server, model and kind of job: jobs, failures, cut-off answers, median time and speed, and the marks. No prompts, answers or senders. Set `field_stats_path` in `config.json` to have it written to a file for another tool to read; off by default.

## Files and retention

- Folder: `~/.local/state/model-router/batch/` (`MODEL_ROUTER_BATCH_DIR`). One `<id>.json` per job (id = 12 hex characters), plus `dispatcher.lock`, `cloud-skip.json`, `mcp-calls.log`.
- Finished jobs are deleted after 24 h; jobs with a handoff note or in a chain after 7 days.
- Don't edit job files by hand while the dispatcher runs.

## Settings (environment)

`MODEL_ROUTER_BATCH_DIR`, `MODEL_ROUTER_WHO`, `STRATA_GATE` (default `strata-gate` on PATH), `MODEL_ROUTER_OMP`, `MODEL_ROUTER_CLOUD_AFTER` (300), `MODEL_ROUTER_BATCH_MAX_WAIT` (43200), `MODEL_ROUTER_RETRY_S` (30), `MODEL_ROUTER_CLOUD_TIMEOUT` (300), `MODEL_ROUTER_BATCH_POLL` (5).
