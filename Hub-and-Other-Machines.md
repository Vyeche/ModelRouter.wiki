# Hub and Other Machines

Model Router runs on one PC. Two optional extras let you use it from elsewhere:

- **The front door** is a small service on an always-on box, such as a home server. It passes chats from other machines to your PC. The PC must be on.
- **The hub** keeps a queue of its own on that box. Jobs wait there while the PC is off, and run when it comes back. Other machines can lend their model servers to it too.

Both are off until you switch them on. The full steps are in [docs/HUB-SETUP.md](https://github.com/Vyeche/ModelRouter/blob/main/docs/HUB-SETUP.md) and [docs/REMOTE.md](https://github.com/Vyeche/ModelRouter/blob/main/docs/REMOTE.md).

## Which one do I need?

| | Front door | Hub |
|---|---|---|
| Where the jobs live | on the PC | on the home server, in an encrypted dataset |
| PC off | chats are told the PC isn't connected | jobs wait, and run when the PC is back |
| Other machines' servers | no | yes, each machine offers its own |
| Files | copies only | copies only |
| Tools jobs | yes, on the PC's Strata | no |

You can run both. A chat then has its PC's `model-router` and the hub's `model-router-hub` side by side.

## How the pieces fit

```
 chat ──► hub on the home server (its own queue, encrypted dataset)
              │
              ├──► the GPU PC's worker ──► Strata, Lemonade turns, its added servers
              │        (it dials in; the hub never reaches into the PC)
              │
              └──► another machine's worker ──► its added servers only
```

Each machine dials out to the hub. The hub never opens a connection to a machine.

## Set it up

1. **Storage on the home server:** an encrypted dataset for jobs, and a secrets folder. See [the home server datasets](#the-nas-datasets) below.
2. **The stack:** `deploy/model-router-stack.yml` in Portainer or any compose tool. The hub's two services start only with `COMPOSE_PROFILES=hub`.
3. **The GPU PC:** its worker gets the hub's address and its own token, with `MR_HUB_LANES=on`.
4. **A chat:** add the hub as a second MCP server, with that chat's own token.
5. **Check it:** send a small job, and sign in to the hub's dashboard.

## The home server datasets

These are the steps used on a real TrueNAS SCALE box. Every setting was read back afterwards.

**The jobs dataset**

1. Pick an owner: a number that no person or other app uses, for example `3170:3170`. The home server needs no user of that name.
2. Create the dataset, only for the hub's jobs:
   - preset **Generic**;
   - encryption **on**, with **Inherit** off, so it is its own encryption root;
   - type **Key**, **Generate key**, **AES-256-GCM**. With a key, the home server unlocks it by itself after a reboot;
   - ACL type **POSIX**, ACL mode **Discard**.
3. Edit its permissions: owner and group = your number, mode **700**, any ACL stripped.
4. Add a snapshot task: for example daily at midnight, kept two weeks. Take one snapshot by hand on day one.
5. Back up the key, and test the backup:
   - Datasets → the dataset → ZFS Encryption → **Export Key**;
   - check it in the home server shell as root. This dry run loads nothing and doesn't stop the hub:
     ```
     umask 077
     read -rs K          # paste the 64-character key, press Enter (nothing shows)
     printf %s "$K" > /tmp/mrk; unset K
     zfs load-key -n -L file:///tmp/mrk <pool>/<path>/<dataset> && echo "KEY OK"
     shred -u /tmp/mrk
     ```
   - keep the key in a password manager, then delete the exported file.

**The secrets folder**

- A folder outside the jobs dataset, mounted read-only at `/secrets`.
- Same owner as the jobs dataset. The folder is mode **700**, each file **600**.
- Make the files in the home server shell as root, after `umask 077`:
  - `machines`: one line per machine, `<name> <token>`;
  - `hub-clients`: one line per chat, `<name> <token>`;
  - `dashboard-token`: one line.
- Send each machine its token straight from the home server, so it never passes through a chat window.

**Check it**

| What | Expected |
|---|---|
| `stat -c '%a %u:%g'` on the dataset's folder | `700 3170:3170` (your number) |
| the secrets folder and files | `700`, then `600` each |
| a job file after the first job | mode `600`, your number as owner |
| snapshots | one by hand, then one a day |
| the key's dry run | `1 / 1 key(s) successfully verified` |

## Add another machine

Any machine on your tailnet can lend its added servers (LM Studio, a llama.cpp server, its own Lemonade) to the hub.

1. Add a line `<name> <token>` for it to the hub's `machines` file. The hub reads the change by itself.
2. On that machine: install the repo, add its servers on its own Settings page, and turn on **Spare servers** there.
3. Run its worker with `MR_HUB_URL`, `MR_HUB_TOKEN_FILE` and `MR_HUB_LANES=on`. It needs no front door.
4. Turn on **Spare servers** on the hub's dashboard too. That one switch lets the hub use added servers at all.

Its servers show up as `<server>@<machine>`. The hub never uses that machine's Strata, Lemonade or cloud: only the servers it offers.

A server on another machine gets a job when:

- the job names it: `model` set to `prov-<server>@<machine>/<model>`;
- or the job is a chat or code job that nothing local has started within 60 seconds.

Code reviews, tools jobs and images never go to an added server. If the machine is off, its servers drop out of the list, and its running jobs go back to waiting.

**The address of a server on that machine itself:** use the machine's tailnet address, not `127.0.0.1`. Model Router keeps `127.0.0.1:13305` for its own built-in Lemonade and refuses it as an added server.

## Connect a chat to the hub

Claude Code:

```
claude mcp add --transport http model-router-hub http://<hub address>:<hub port>/mcp \
  --header "Authorization: Bearer <this chat's token from hub-clients>"
```

Other clients: an MCP server of type `http` at that address, with the same header.

On the hub a chat sends **file copies**, never paths, and no tools jobs. It sees only its own jobs.

## The hub's dashboard

- It asks everyone to sign in, with the token in `dashboard-token`. The browser keeps the sign-in for 30 days.
- A badge next to the title says **Hub server** on the hub's dashboard and **This PC** on a PC's own. The browser tab's name says the same.
- The **Servers** page lists each machine: its Strata and Lemonade, its added servers, and when it was last seen.

## Safety

- One token per machine and one per chat. A token found in both files works as neither.
- Keep the hub's ports on the tailnet only. A tailnet access rule can limit them to your own devices.
- Prompts and answers stay in the encrypted dataset. Nothing private goes in the repo.
- The hub refuses file paths and tools jobs, and gives each chat only its own jobs.
- A machine's token can't send jobs: it only takes the jobs meant for that machine.

## Technical details

| Where | Setting | What it does |
|---|---|---|
| hub | `MR_HUB=on` | serves at all |
| hub | `MODEL_ROUTER_HUB_MACHINE` | the GPU PC's name, from `machines` |
| hub | `MR_HUB_MACHINES_FILE`, `MR_HUB_CLIENTS_FILE` | default `/secrets/machines`, `/secrets/hub-clients` |
| hub | `MODEL_ROUTER_BATCH_DIR=/jobs` | the jobs dataset |
| hub's dashboard | `MR_DASH_TOKEN_FILE`, `MR_DASH_HOSTS`, `MR_DASH_BIND` | sign-in token, the addresses it answers on, where it listens |
| a machine | `MR_HUB_URL`, `MR_HUB_TOKEN_FILE`, `MR_HUB_LANES=on` | the hub's address, its token, take jobs |
| stack | `MR_JOBS_DIR`, `MR_HUB_SECRETS`, `MR_HUB_USER`, `COMPOSE_PROFILES=hub` | the dataset, the secrets folder, the owner, switch the hub on |
