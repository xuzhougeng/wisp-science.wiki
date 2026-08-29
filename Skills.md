*English · [简体中文](Skills-zh)*

# Skills

A **skill** is a packaged SKILL.md workflow. v1.7.1 ships **34** bundled skill directories.

You can still describe the task in plain language. You can also attach a skill for the next turn: type / in the composer and pick one. That chip lasts one turn; it does not rewrite project settings.

![Pick a skill from the composer](images/13-slash.png)

## Settings → Skills

**Settings → Skills** lists every discovered skill with its **scope** and source path.

- **Add skill** — install or update a global skill from a SKILL.md, a skill folder, or a ZIP (SKILL.md at the root or one wrapping folder).
- **Reload skills** — rescan without restarting Wisp. Newly found skills are enabled; ones you disabled stay disabled.
- Project-only skills go in <project>/.wisp/skills/<name>/SKILL.md, then Reload skills.
- Only global skills can be deleted here. Plugin skills are managed on their plugin card.

![Settings → Skills: 34 visible, 34/34 enabled](images/07-skills.png)

Same-name precedence: bundled, then project, then global, then extra (WISP_SKILLS_PATH), then plugin. A plugin never replaces a host skill of the same name.

The **Capabilities** summary splits enabled skills into bundled vs project-added (project + global + extra + enabled plugin).

## The 34 bundled skills

### Literature — bear-* and reviews

These search for real papers and never invent a citation. Retrieval goes through scimaster-cli (installed by local-env-setup).

| Skill | What it does |
|---|---|
| `bear-support` | What real literature backs this claim? |
| `bear-counter` | What would a reviewer hit this with? |
| `bear-review` | Both sides: strongest support vs most dangerous challenge |
| `bear-scoop` | Has someone already done this idea? |
| `bear-propose` | Pre-project: collision, quiet-zone support, challenges |
| `bear-map` | Concept map around a term; every node anchored to a real paper |
| `bear-trace` | How a problem evolved — backward and forward |
| `bear-onboard` | New field, fast: map (space) + evolution (time) |
| `literature-review` | Multi-source reviews; every citation from a live lookup |
| `audit-biomedical-paper-evidence` | Audit figures, mechanisms, causality and limits on a paper you provide |

### Documents, figures, writing

| Skill | What it does |
|---|---|
| `figure-composer` | Publication-grade multi-panel figures from a claim, data paths, or an image |
| `figure-style` | Legibility rules; load before plotting |
| `figure-duplicate-audit` | Look for reused, transformed, or empty panels |
| `journal-club-ppt` | Paper PDF to group-meeting slides |
| `paper-narrative` | Judge and reshape the manuscript story |
| `pdf-explore` | Questions that need the attached PDF contents |
| `indication-dossier` | Sourced therapeutic-indication dossier |
| `social-note` | Paste-ready Xiaohongshu / WeChat / tweet copy |
| `word-zotero-citations` | Dynamic Zotero citations in Word DOCX |
| `distill-concept-books` | Distill a methods book into a task skill (local OCR, no source identity leaked) |

### Environment and compute

| Skill | What it does |
|---|---|
| `local-env-setup` | Bootstrap uv/Python, Node + scimaster-cli, pixi |
| `compute-env-setup` | Reproducible Python or R env on a chosen context |
| `probe-compute-environment` | Inspect a registered host and persist its profile |
| `remote-compute-ssh` | Recoverable SSH Runs with live, model-free progress |
| `pixi-environment-builder` | Create, migrate, or debug pixi environments |
| `public-data-access` | Plan and validate GEO / SRA / TCGA / GTEx / DepMap pulls |
| `singlecell-qc` | Human-in-the-loop scRNA-seq QC in Python or R |

### Extending Wisp and other

| Skill | What it does |
|---|---|
| `customize` | Create a specialist or a project-local skill |
| `skill-creator` | Author, validate and evaluate skills |
| `self-awareness` | Wisp real tool surface and runtime boundaries |
| `custom-theme` | Write a theme.css that uses documented tokens |
| `browser-use` | Drive the real Chrome session (shared or workspace) |
| `analysis-workflow` | Organize multi-step analyses into reproducible modules |
| `agent-infini` | InfiniSynapse CLI for multi-turn DB/RAG analysis |

There are no bundled GPU biomodel skills (alphafold2, openfold3, boltz, and similar) in v1.7.1.

## MCP — Settings → Connections

Public databases are not 24 separately installed servers. v1.7.1 ships **one featured bio-tools package** plus **ketcher**. The live Connections page header is **Connections (23)** (BioMart, bioRxiv, Cancer Models, …). The sidebar Capabilities line may show a nearby MCP count (e.g. 24 MCP) — that is not 24 independently installed servers.

**Settings → Connections**:

- **Featured** — bundled bio-tools (and ketcher). Toggle them here.
- **Custom** — **Add connection**: **Local command** (executable + args; env vars go in password fields and the keyring) or **Remote URL** (optional OAuth). **Test**, then save.

![Settings → Connections (23), Featured bio-tools](images/08-connections.png)

The built-in agent discovers tools with search_mcp_tools and calls them with use_mcp_tool. Describe the database or goal; do not guess tool names. Connection changes apply to new sessions.

MCP secrets live in the OS keyring (not SQLite). Shared API keys can also sit under **Settings → Credentials**.

## Plugins

**Settings → Plugins → Install plugin** accepts a local ZIP or an HTTPS release asset (SHA-256 required for remote). Install does not run package postinstall scripts.

Expand **Details** to see skills, MCP commands, checksum status and runtime. **Enable & use** / **Use in new session** starts a fresh conversation. Plugin skills show a Managed-by badge on the Skills page.

![Connections: Approval scope Ask, Featured Bundled Bio-Tools](images/08-connections.png)

When a tool presents an MCP App, Wisp opens it as a center tab beside chat. Treat third-party plugins as having your user file permissions.

## Next

- [Interface Guide](Interface-Guide) — slash picker and commands
- [Browser](Browser) — browser-use needs the real Chrome bridge
- [Configuration](Configuration) — credentials for SCIMaster / OpenAlex / NCBI
