# Handoff notes and chains

So the next model (or the next chat) can carry the work on without the whole conversation.

## Handoff notes

- After a job answers, the **same model on the same server** writes a short note. Headings: **Task, Done, Key results, Files, Left to do, Open questions**. At most about 200 words (600 tokens).
- For a cloud job, the note goes through the cloud order again, so it may come from a different cloud model than the one that answered. The note's `by` field says which.
- The note is saved in the job file under `handoff`. `result` shows it after the answer, under "--- Handoff note (by …; follow up with continue_from=<id>) ---". The dashboard shows it too.
- If the model can't write one (switched, busy, failed, empty answer, or the worker died), a **plain note** is made from the job itself: description, model and server, files, and the start of the answer. Its `by` says why, e.g. "plain (the model couldn't write one: …)".
- **Yes/no jobs get no note.**
- While the note is being written, `result` says "(The handoff note is being written.)".

## Follow-up jobs: `continue_from`

- **Files carry over.** A follow-up that names no files gets the earlier job's files, if they still exist. Its prompt says which files it has, and says so when they are missing or when the earlier answer was cut off. Images are not carried: attach them again.
- **Cut-off answers are flagged.** An answer that ran out of room is marked, and the note says so, so the next model doesn't treat it as finished.

`continue_from=<job id>` (CLI `--continue-from ID`) makes a follow-up job.

- It waits until the earlier job is `done` **and** its note is written. `result` and `queue` show "waiting for earlier job <id> to finish" or "earlier job <id>'s handoff note".
- Then it runs with this put before its own prompt:
  1. "You are continuing earlier work: job <id>, done by <model> on <server>."
  2. The earlier job's handoff note.
  3. The earlier task (trimmed to about 3,000 characters, start and end).
  4. The earlier answer (trimmed to about 8,000 characters, start and end).
  5. "Your task now": the new prompt.
- It is matched to a model by **its own** prompt. A Strata job can be followed up on Lemonade, or (with `cloud_ok`) in the cloud.
- Any caller can continue any job. It can be submitted while the earlier job is still waiting or running.
- Each follow-up adds a step: step 2, step 3, … All steps share the chain id (the first job's id).
- If the earlier job fails, expires or is cancelled, the follow-up fails and says why. If it had already ended badly at submit time, the submit is refused.
- Each note is written from the prompt **as it ran** (earlier note included), so step 3's note still carries what step 1 found.

## The order rule (important)

**Submit the follow-up only after the first job's id has come back.**

Never send the first `submit` and the follow-up `submit` in the same set of parallel tool calls. The follow-up needs the real id. A client that sends both at once gets a follow-up without `continue_from`, which runs with no context. The server refuses unknown argument names and logs each call (see [Clients](Clients)), and the tool text says this rule plainly.

## The cloud rule

A follow-up may use `cloud_ok` **only if the job it continues had `cloud_ok` too**. The earlier prompt, answer and note travel with the follow-up, so a local-only job's content must never reach the cloud through a chain. A follow-up of a local-only job with `cloud_ok` is refused at submit.

A follow-up of a `cloud_ok` job may still leave `cloud_ok` off and stay local.

## Retention

- Jobs with a handoff note, and follow-ups in a chain: kept **7 days** after they finish.
- Other finished jobs: **24 hours**.
- After that the job file is deleted and `continue_from` that id is refused ("no job … (finished jobs are kept 1 to 7 days)").

## Examples

### MCP (Claude Code, OMP, OpenCode)

Step 1:

```json
{"name": "submit", "arguments": {
  "prompt": "Read the attached log and list every dataset whose backup failed, with the error line.",
  "description": "Find failed datasets in last night's backup log",
  "file_paths": ["/home/you/logs/backup.log"]}}
```

Reply: `Queued as job 44f38ae14757, waiting for any loaded model. … collect it with result (job_id 44f38ae14757).`

Step 2, **after** that reply:

```json
{"name": "submit", "arguments": {
  "prompt": "For each failed dataset, suggest the most likely cause and one check to confirm it.",
  "description": "Likely causes for the failed backups (step 2)",
  "continue_from": "44f38ae14757"}}
```

Reply: `Queued as job 9436d53c53e2, … It continues job 44f38ae14757 (step 2): that job's handoff note and answer go before your prompt. …`

Collect:

```json
{"name": "result", "arguments": {"job_id": "9436d53c53e2", "wait_seconds": 300}}
```

### Terminal

```
id1=$(model-router batch submit --desc "Find failed datasets" --file backup.log "List every dataset whose backup failed.")
model-router batch submit --desc "Likely causes (step 2)" --continue-from "$id1" "For each one, suggest the likely cause and a check."
model-router batch list            # shows [step 2, after <id1>]
model-router batch result <id2> --wait 300
```

`submit` prints the id on stdout and "waiting for …" on stderr, so `$(…)` captures just the id.
