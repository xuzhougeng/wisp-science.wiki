*English · [简体中文](Execution-Contexts-zh)*

# Execution Contexts

An **execution context** is a place Wisp can run code: **Local** (always there), **WSL**, or **SSH**. Manage hosts in **Settings → Environments**. Which host a *conversation* may use is a separate choice — the composer **Compute** menu.

## Add and probe a host

Click **+ Add SSH host**. You can also **Import all from ~/.ssh/config**. Fill:

1. **Name** — what you see in chat, e.g. `gpu-lab`.
2. **HostName**, **user**, **port**.
3. **Auth** — prefer key / agent. The key file is a *path* on this machine (`~/.ssh/id_ed25519`). Wisp never copies the private key into SQLite.
4. Optional notes for the agent (scheduler, partition, modules, conda).

Click **Test connection**, then add. On the list: **Probe context**, **Configure path**, **Edit server**. Probe records OS, CPU, GPU, Python, R, SLURM.

You can **import ~/.ssh/config** in one shot; still probe each host. On Windows, **Import WSL** registers installed distributions.

![Environments: Local and probed local-lab](images/05-environments.png)

A host that has never been probed cannot be used. That gate is not skippable.

**Project ZIP does not include SSH hosts or keys.** After you move machines, add and probe servers again.

## Compute menu and the default star

Registering a server does not grant it to every chat. Open the agent-options **Compute** submenu and attach the host to *this* conversation.

Click the star on a row to mark it **Preferred**. Later `python` / `r` calls that omit `context_id` run there instead of local, and the host is auto-attached on first use. Pass `local` explicitly to stay on the laptop. Click the star again to clear.

## Runs that outlive chat

Long work goes through a structured **Run** (`run_in_context`), not a blocking shell call:

- It **survives a disconnect.** Close the laptop; the job keeps going.
- Progress is **model-free.** `monitor_run` streams live cards without spending tokens.
- `get_run` / `cancel_run` fetch status or stop it.

Each conversation has its own Python/R kernel. Parallel sessions do not share in-memory state.

![Compute menu with a preferred SSH host](images/12-compute.png)

Free-form `ssh`, `scp`, and `rsync -e ssh` inside `shell` are **disabled**. Remote work always goes through the registered alias.

## File transfer

`transfer_between_contexts` (and Files-panel **Upload**) create a persisted `file_transfer` Run.

| `route` | What happens |
|---|---|
| **auto** | Use a verified A→B trust edge if one exists; otherwise relay |
| **direct** | Requires a verified edge. Runs on A; prefers rsync, falls back to scp |
| **relay** | Download to a private temp dir on this machine, then upload with B’s credentials |

Trust (`configure_ssh_trust`) always needs your approval. The private key never leaves A.

Existing destinations are never overwritten. Progress shows in the composer transfer tray.

From **Files**, pick an SSH context, open the folder, and use **Upload** or drop files. Same Run type; no agent required. See [Files and Projects](Files-and-Projects).

## Run results & cleanup

When a Run finishes, **Run results & cleanup** lets you:

- **Download selected** — pull chosen outputs back
- **Delete selected** — remove chosen remote files
- **Clean entire workspace** — wipe the Run’s remote workspace

The dialog title is **Run results & cleanup**. Buttons: **Download selected**, **Delete selected**, **Clean entire workspace**.

Harvested files that were too large to pull stay on the ledger as remote artifacts. Dropping the SSH host from Settings marks those URIs **source-discarded**.

## Connectivity gate

A failed probe, upload or launch opens a gate on that host: further managed attempts fail *without contacting the server*. Fix the connection, then probe again. No auto-retry — that is how you avoid lockouts.

Batch SSH/SCP always sets OpenSSH `IdentitiesOnly`. If you use a non-default agent key, name its `IdentityFile` in Wisp or in SSH config.

## Terminal

**Open terminal** on a context docks a real PTY (local shell, `wsl.exe`, or OpenSSH). Terminals are for you; Runs are for durable jobs. Scrollback is not saved to SQLite.

## Next

- [Files and Projects](Files-and-Projects) — Files panel, ZIP, exclusions
- [Skills](Skills) — `remote-compute-ssh`, `probe-compute-environment`, `compute-env-setup`
