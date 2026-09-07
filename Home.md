*English · [简体中文](Home-zh)*

# Wisp Science

**The open-source, local-first AI research workbench.**

WISP — *Workspace for Intelligent Scientific Practice*.

Search the literature, run Python and R, query ~80 scientific databases, and keep the trail — figures, runs, decisions, and drafts — in one project. Your data, conversations, and credentials stay on your machines.

Bring your own model. Keep your science.

![Home: Example project, Workspace, Import project, + New project](images/01-home.png)

> **Local-first is literal.** Projects, conversations, artifacts and settings live in SQLite on your disk. API keys, SSH passwords, App Secrets and MCP tokens live in the OS keyring — never in that database. Nothing is uploaded except the model provider you configure and the databases you explicitly query.

## Start here

| If you want to… | Read |
|---|---|
| Install it and open the bundled demo | **[Getting Started](Getting-Started)** |
| Map Settings and add a model / ACP agent | **[Configuration](Configuration)** |
| Register SSH/WSL, submit Runs, transfer files, clean up | **[Execution Contexts](Execution-Contexts)** |
| Browse files, export/import a project, import Codex/Claude | **[Files and Projects](Files-and-Projects)** |
| Use bundled skills, MCP bio-tools, plugins | **[Skills](Skills)** · **[Bioinformatics Databases](Bioinformatics-Databases)** |
| Drive your real Chrome session | **[Browser](Browser)** |
| Composer, slash commands, trajectory, share | **[Interface Guide](Interface-Guide)** |
| Pair Feishu / WeChat | **[Remote Access](Remote-Access)** |

## What you can do

**An agent that does the work.** Bring an OpenAI-compatible or Anthropic model, or drive Codex / Claude Code over ACP. The agent reads and writes project files, runs shell, and loads reusable Skills (`SKILL.md`) without flooding the prompt. Approval gates stay on unless you opt into **Full Permission**.

**Compute from laptop to remote servers.** Persistent Python and R kernels keep variables across cells and turns. Each conversation gets its own isolated kernel. Register local, WSL, and SSH hosts once; probe hardware; submit long **Runs** with live logs. Keys stay in the OS keyring.

**Built for science.** PubMed, GEO, UniProt and ~80 other databases through the native `mcp_bio` catalog (23 connectors, 247 tools). Offline previews for notebooks, PDFs, Office files, and images. Isolated explorations. A Publication Workspace that freezes manuscript revisions into Evidence Capsules.

**A workbench that remembers.** Restart and the full history is back. Undo a turn's file edits. Attach artifacts, files, and runtimes with `@`; search saved sessions with `#`; apply a skill with `/`. Encrypted manual sync and project transfer — nothing syncs in the background.

## Two ways to run it

- **Desktop app** (Tauri + WebView) — the full interface this wiki describes.
- **CLI** (`wisp-science` after install, or `cargo run -p wisp-cli` from source) — same agent loop, same skills, same Python/R REPLs, no window.

## Project links

- Repository: <https://github.com/xuzhougeng/wisp-science>
- Releases: <https://github.com/xuzhougeng/wisp-science/releases>
- Homepage: <https://wispscience.com/>
- License: AGPL-3.0-only (see `THIRD_PARTY_LICENSES.md` in the repo and in `skills/`)

---

*This wiki documents Wisp Science **v1.9.0**. The Skills and Bioinformatics Databases pages match the bundled `skills/` tree and the native `wisp-bio` catalog. Where a page describes a boundary or a known limitation, it says so explicitly.*
