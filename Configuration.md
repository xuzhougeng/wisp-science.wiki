*English · [简体中文](Configuration-zh)*

# Configuration

Open **Settings** from the sidebar gear. v1.7.1 lists these pages:

| Nav | What it is |
|---|---|
| **General** (first Settings page) | Language, workspace folder, resume last conversation, send/newline shortcuts, desktop notifications, selection quick actions, check for updates |
| **Session** | Auto-compact long chats, continue after `max_tokens` truncation, proxy |
| **Appearance** | Theme, fonts, **Custom theme** CSS |
| **Pet** | Optional companion |
| **Models** | HTTP model profiles **and** the **ACP Agents** tab |
| **Quick Actions** | Selection-menu actions bound to a Workflow |
| **Workflows** | Reusable multi-step workflows |
| **Specialists** | Saved agent personas |
| **Memory** | Project memory and global habits |
| **Skills** | Enable/disable, **Add skill**, **Reload skills** — see [Skills](Skills) |
| **Plugins** | Feature plugins / MCP Apps |
| **Browser** | Auto-open, auto-close tabs, block/prefer lists — see [Browser](Browser) |
| **Connections** | Native `mcp_bio` connectors (23 domains) + custom MCP — see [Bioinformatics Databases](Bioinformatics-Databases) |
| **Remote Access** | Manual project sync, Feishu / WeChat / StickS3 — see [Remote Access](Remote-Access) |
| **Credentials** | Service keys in the OS keyring |
| **Permissions** | Remembered Allow grants (not once-only approvals) |
| **Environments** | Local / WSL / SSH — see [Execution Contexts](Execution-Contexts) |
| **Storage** | Data location and disk use |
| **Usage** | Token use by workspace |

![Settings in v1.7.1](images/02-settings.png)

You can also ask in chat — “make the font larger”, “switch to dark”, “how much space does this project use” — and the agent uses the `configure` tool. API keys, model profiles, workspace directory and proxy still only change in Settings.

![Models overview](images/03-models.png)

## Models vs ACP Agents

**Settings → Models** has two tabs.

**Models** is the built-in Wisp agent: HTTP APIs (OpenAI-compatible, OpenAI Responses, Anthropic). **Quick setup:** offers Kimi / GLM / DeepSeek / Kimi Coding / GLM Coding. The list button is **Add API access** (shared Base URL + key, then per-model cards).

![Add API access](images/04-model-edit.png)

**ACP Agents** is a separate local process (Codex, Claude Code, …) over Agent Client Protocol. Do **not** put an ACP launch command in an HTTP model row.

Prerequisites: Node.js, the underlying agent logged in, and an ACP adapter (`npx -y @agentclientprotocol/codex-acp` or `@agentclientprotocol/claude-agent-acp`). Plain `codex` / `claude` / `claude -p` are not ACP agents.

Click **Add ACP Agent**. Fill **Label**, **Command** (executable only, e.g. `npx` or `npx.cmd` on Windows), and **Arguments** (one per line). **Save**, then **Test Connection**. For terminal-style login, Wisp opens the adapter’s command in the integrated terminal; finish login there, then test again.

![ACP Agents list](images/18-acp.png)

The composer model picker lists HTTP models and ACP agents. Switching a populated conversation to ACP keeps the draft and opens a new empty ACP session.

## Credentials and the keyring

**Settings → Credentials** stores built-in keys (OpenAlex, InfiniSynapse, SCIMaster, NCBI) and custom entries. Every secret is in the OS keyring, not project SQLite. Saved fields show **Configured**; leaving a field empty keeps the stored value.

![Credentials](images/10-credentials.png)

**Add credential** asks for a service name, the environment variable the skill/MCP reads (e.g. `METASO_API_KEY`), and the value. Custom credentials inject into newly started local Python and MCP processes only — not WSL/SSH. Model API keys belong on the model profile.

## Other pages in brief

- **Appearance** — theme, UI/code fonts, **Import CSS** / **Clear** for a custom theme. The `custom-theme` skill can write a `theme.css` for you.
- **Memory** — confirmed project notes in `.wisp/memory`; global habits in the app database. Nothing is saved until you confirm.
- **Plugins** — **Install plugin** from a local ZIP or an HTTPS asset with SHA-256. Enable per project. See [Skills](Skills#plugins).
- **Permissions** — revoke remembered session/project/global Allows.
- **Storage / Usage** — where the database lives, and token totals.

## Next

- [Execution Contexts](Execution-Contexts) — Environments and Runs
- [Remote Access](Remote-Access) — Feishu / WeChat
- [Browser](Browser) — Settings → Browser and the extension
