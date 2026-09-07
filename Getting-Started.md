*English · [简体中文](Getting-Started-zh)*

# Getting Started

## Install

Download from [GitHub Releases](https://github.com/xuzhougeng/wisp-science/releases). The installer bundles the 34 skills and the native scientific catalog, so a release is self-contained.

| Platform | Package |
|---|---|
| Windows | Signed MSI / NSIS. Needs the WebView2 Runtime (Windows 10/11 usually has it; the installer acquires it when missing). |
| macOS | Signed, notarized `.dmg` (Apple Silicon + Intel). Uses system WebKit. |
| Linux | `.deb` / AppImage (x86_64 + aarch64). |

In-app updates are signed the same way. Windows code signing is provided by SignPath.

## First run — no API key

1. Open the app. On the projects screen you will see a bundled **Example** project — a full RNA-seq trajectory you can browse without configuring a model.
2. The example is **view-only**: you cannot create conversations or send messages there. Use it to see what a finished run looks like.
3. Then create your own project and add a model.

![Home with Example project and + New project](images/01-home.png)

## Add a model

Open any project, then **Settings → Models**.

If you use **Kimi**, **GLM**, **DeepSeek**, **Kimi Coding**, or **GLM Coding**, click **Quick setup:** and fill in the model ID and API key.

![Models list](images/03-models.png)

The list button is **Add API access**. Shared **Base URL** and **API key** sit at the top; each model card has Protocol, Model ID, Display name, and image-capability checkboxes.

1. **Provider** — OpenAI-compatible, OpenAI Responses API, or Anthropic.
2. **API URL** — the vendor's base URL. Do not append `/v1`, `/chat/completions`, `/responses`, or `/v1/messages`; Wisp adds the path.
3. **Display name** — only for the picker, e.g. `Lab DeepSeek`.
4. **Model ID** — must match what the API accepts.
5. **Max output tokens / context window** — catalog-known IDs (models.dev) auto-fill documented ceilings.
6. **API key** — stored in the OS keyring, not SQLite.

Click **Verify**, then **Save**. Pick the model in the composer.

![Add API access](images/04-model-edit.png)

Codex / Claude Code are not HTTP models. Add them under **Settings → Models → ACP Agents**. See [Configuration](Configuration).

## Create a project and ask

A project is a directory plus its conversations, Python/R environment, artifacts and research graph. Point it at a real working directory.

Try:

- *"Load `data/counts.tsv` and show me the distribution of library sizes"*
- *"Find recent papers on this gene and tell me which ones actually replicate"*
- *"Set up my local environment"*

`local-env-setup` bootstraps **uv / Python** (`.wisp/python/.venv`), **Node + `scimaster-cli`** for the `bear-*` literature skills, and **pixi**. **R is opt-in:** you install `Rscript` and `jsonlite` yourself. Wisp never installs R packages automatically.

## Where things are stored

| What | Where |
|---|---|
| Projects, conversations, artifacts, settings | SQLite on your disk |
| API keys, SSH passwords, channel secrets | OS keyring — never the database |
| Bundled skills | `skills/` (34 `SKILL.md` packages), inside the installer |
| Bundled scientific retrieval | Native `mcp_bio` catalog in-process: 23 connectors, 247 tools. Toggle domains in **Settings → Connections**. |
| Python venv | `.wisp/python/.venv` in the project |

## Next

- [Configuration](Configuration) — Settings map, ACP, credentials
- [Execution Contexts](Execution-Contexts) — SSH hosts and Runs
- [Skills](Skills) — the 34 bundled workflows
- [Bioinformatics Databases](Bioinformatics-Databases) — 23 MCP connectors, 247 tools
- [Interface Guide](Interface-Guide) — composer, slash commands, trajectory
