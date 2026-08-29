*English · [简体中文](Interface-Guide-zh)*

# Interface Guide

Three columns: sessions on the left, the conversation in the middle, a right pane you assemble from tabs. The window title is `wisp science — <project>`.

![Workspace with share, context gauge, and Files](images/11-workspace.png)

## The composer

Placeholder: Ask anything — @ for artifacts, # for sessions, / for skills, Ctrl+K to search…

| Type | To |
|---|---|
| `@` | Attach an artifact, file, runtime or project context |
| `#` | Reference another session |
| `/` | Commands, skills and workflows |
| `Ctrl+K` / `⌘K` | Search |
| `Ctrl+P` / `⌘P` | Action palette |

Enter sends, Shift+Enter is a newline. Drag the top edge to resize. Drop files to attach (100 MB limit).

Type `/` for the picker. Selecting a skill or workflow attaches a chip for the next turn. Built-in commands run immediately (or fill the box for you to confirm).

![Slash command picker](images/13-slash.png)

### Slash commands

The live picker shows at least `/compact`, `/fork`, `/btw`, `/rewind`, `/review`, `/remember`. Also available from the docs:

| Command | What it does |
|---|---|
| `/compact` | Archive full history, then compress context |
| `/rewind` | Preview and undo the last turn |
| `/context` | Open Context usage (the % gauge) |
| `/share` | Share as a long image: PNG or HTML |
| `/skills` | Open Settings → Skills |
| `/files` | Open the Files panel |
| `/upload` | File upload dialog |
| `/trajectory` | Open the trajectory inspector |
| `/fork` | Branch the conversation |
| `/btw` | Side chat |
| `/review` | Run the reviewer |
| `/remember` | Draft a memory note (confirm before save) |
| `/save-as-skill` | Prefill turn this session into a skill |

`/share` is the same entry as the topbar share icon (left of the bell). PNG uses the conversation Markdown rendering. `/compact`, `/fork` and `/rewind` appear in ordinary Wisp sessions only.

## Agent options

The slider icon next to the composer opens a menu. Live v1.7.1 rows:

- **Plan first**
- **Full Permission** — auto-approve tools for this conversation (desktop only; Feishu/WeChat cannot turn it on)
- **Delegation**
- **Completion** (e.g. Inline)
- **Auto-review**
- **Analyze tool failures**
- **Reviewer model**
- **Memory**
- **Specialist**
- **Compute** — which registered servers this conversation may use; star a row for Preferred; **Manage environments in Settings**

![Compute submenu with a Preferred host](images/12-compute.png)

## Context gauge

The composer shows a context % (4% in the live shot). Click it or run `/context` for a breakdown. Near the ceiling you get a nudge to Compact or start a new session. **Settings → Session** can auto-compact long chats.

## Trajectory and share

The timeline icon between Share and the inbox bell (or `/trajectory`) opens **Trajectory**. The chat stays put. **Export HTML** writes a self-contained page of the persisted trajectory. `/share` exports PNG or HTML of selected messages.

## Right pane and sidebar

Sidebar: **New session**, **Search**, **New group**, **Files**, **Research graph**, **Publication**, **Library**. Footer: Capabilities counts (e.g. 34 skills · 24 MCP · 0 mem), Feedback, Settings.

Right tabs include facts, Agents, **Files**. See [Files and Projects](Files-and-Projects).

Right-click a session for **Export session**, **Copy to another project...**, **Move to another project...**, Pin, Rename, Delete.

![Session context menu](images/15-session-menu.png)

## Library

Starred code, figures and highlights across projects. Versions are immutable; v1 stays the original.

## Other

- **Terminal** — local or SSH dock; see [Execution Contexts](Execution-Contexts)
- **Privacy mode** — Ctrl+Shift+H or the palette: hide project cards for a recording
