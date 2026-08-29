*English · [简体中文](Files-and-Projects-zh)*

# Files and Projects

## Files panel

The right-pane **Files** tab browses the current project. **File location** defaults to **This project**. Toolbar: **New file**, **New folder**, **Refresh**, **Select**. Right-click to rename or delete. Names cannot contain path separators; Wisp never overwrites an existing entry. Deleting a non-empty folder asks for confirmation. Right-click a folder to add its path to chat.

Switch **File location** to a probed SSH host to open that user’s home:

- type an absolute path or `~/...` and press Enter
- go to parent / open children
- see non-hidden names and sizes
- **Upload** (or drop files) into the current remote folder — a `file_transfer` Run; existing remote paths are not overwritten
- right-click **Download** through the native save dialog

![Files panel](images/14-files.png)

Remote create / rename / delete from Files is out of scope. Previews are bounded (about 1 MiB / 8 000 lines for text). Remote PDF and Office use the same validators as local; oversized or unsafe archives are refused.

## Project ZIP vs open in place

Two different ways to bring a project onto a machine:

**Export ZIP** — **File → Export current project**, or the download arrow on the project card. Wait until agent turns, ACP turns, runtime writes and Runs have finished. Wisp writes `wisp-project-<name>.zip` and only publishes it after a manifest check. Do not copy the temp file while the progress card is still running.

**Import a ZIP archive** — on the projects screen, **Import project**, pick the ZIP, then a new parent folder. Wisp creates the project directory and validates the manifest. Progress sits in the lower-right; other projects stay usable.

![Import project](images/16-import-project.png)

![Export current project](images/17-export-project.png)

**Open a folder in place** — **Import project → Open a folder in place**. Registers the folder you already copied or cloned. Conversation history that lives only in another machine’s SQLite is **not** recovered; use ZIP when those records must move.

The ZIP holds workspace files plus project-owned conversations, artifacts, Runs, plans, provenance and the research graph.

**Deliberately excluded:**

- API keys and other keyring secrets
- global settings and model profiles
- SSH / WSL execution-context configuration
- resumable ACP process / session bindings

Imported jobs that were still “active” become `lost`. Importing the same project ID twice on one device is rejected. Symbolic links are listed, not followed.

For day-to-day switching, **Settings → Remote Access** has **Manual project sync** (**Sync now**). Nothing syncs in the background.

## Session ZIP

Right-click a session and choose **Export session**. That ZIP is one conversation, not the whole workspace. The same menu also has **Copy to another project...** and **Move to another project...**.

![Session context menu](images/15-session-menu.png)

## Codex / Claude import

**Edit → Import Codex session** scans `~/.codex/sessions` by default.

**Edit → Import Claude Code session** scans `~/.claude/projects`.

Pick **Source** (local, WSL, or a registered SSH host), preview a session, then **Import** or **Import all**. Imports land in `codex` / `claude` session groups. Re-importing fast-forwards an unchanged thread; it will not overwrite a conversation you already continued in Wisp.

Imported content is the transcript only — not Codex/Claude credentials, model settings, MCP config, or process state.

## Delete a project

On the project card, **Delete** offers two choices:

- **Remove from Wisp only** — drop metadata; keep the directory on disk
- **Delete project and local data** — second warning shows the exact path; **Permanently delete** stays disabled for five seconds

Escape from the second dialog returns to the first. Escape again cancels.

## Next

- [Execution Contexts](Execution-Contexts) — SSH browse, upload, cleanup
- [Configuration](Configuration) — models and credentials (not in the ZIP)
