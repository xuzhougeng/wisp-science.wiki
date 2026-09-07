*English · [简体中文](Skills-zh)*

# Skills

A **skill** is a packaged `SKILL.md` workflow — instructions, conventions, and sometimes scripts. When the request matches, the agent loads it. v1.9.0 ships **34** bundled skill directories. The Skills settings header reads **34 visible · 34/34 enabled**.

You can still describe the task in plain language. You can also attach a skill for the next turn: type `/` in the composer and pick one. That chip lasts one turn; it does not rewrite project settings.

![Pick a skill from the composer](images/13-slash.png)

## Settings → Skills

**Settings → Skills** lists every discovered skill with its **scope** and source path.

- **Add skill** — install or update a global skill from a `SKILL.md`, a skill folder, or a ZIP (`SKILL.md` at the root or one wrapping folder).
- **Reload skills** — rescan without restarting Wisp. Newly found skills are enabled; ones you disabled stay disabled.
- **Enable visible** / **Disable visible** — bulk toggle the current filter.
- Project-only skills go in `<project>/.wisp/skills/<name>/SKILL.md`, then **Reload skills**.
- Only global skills can be deleted here. Plugin skills are managed on their plugin card.

![Settings → Skills: 34 visible, 34/34 enabled](images/07-skills.png)

Same-name precedence: bundled, then project, then global, then extra (`WISP_SKILLS_PATH`), then plugin. A plugin never replaces a host skill of the same name.

The **Capabilities** summary splits enabled skills into bundled vs project-added (project + global + extra + enabled plugin).

The agent finds skills with `search_skills` / `list_skill_catalog` and loads one with `use_skill`. Search is local lexical retrieval (including bounded CJK character terms). It does not call an embedding service.

## The 34 bundled skills

These are every directory under `skills/` that ships a `SKILL.md`. There are no bundled GPU biomodel skills (`alphafold2`, `openfold3`, `boltz`, and similar) in v1.9.0.

### Literature — `bear-*` and reviews

These search for real papers and never invent a citation. Retrieval goes through `scimaster-cli` (installed by `local-env-setup`).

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
| `local-env-setup` | Bootstrap uv/Python, Node + `scimaster-cli`, pixi |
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
| `custom-theme` | Write a `theme.css` that uses documented tokens |
| `browser-use` | Drive the real Chrome session (shared or workspace) |
| `analysis-workflow` | Organize multi-step analyses into reproducible modules |
| `agent-infini` | InfiniSynapse CLI for multi-turn DB/RAG analysis |

## MCP — Settings → Connections

Public databases are **not** 23 separately installed servers. v1.9.0 ships **one native in-process catalog** (`mcp_bio`): **23 connectors, 247 tools**, covering ~80 upstream databases. There is **no** bundled ketcher server and **no** Python `mcp-servers/bio-tools` process.

Every tool name is listed on **[Bioinformatics Databases](Bioinformatics-Databases)**.

**Settings → Connections**:

- **Featured** — the 23 native connectors (BioMart, bioRxiv, Cancer Models, CellGuide, ChEMBL, Chemistry, Clinical Genomics, Clinical Trials, Drug Regulatory, Expression, Genes Ontologies, Genomes, Human Genetics, Literature, Omics Archives, Protein Annotation, PubMed, Regulation, Research Resources, RNA, Structures Interactions, Variants, ZINC). Toggle a connector to hide its tools from new sessions.
- **Custom** — **Add connection**: **Local command** (executable + args; env vars go in password fields and the keyring) or **Remote URL** (optional OAuth). **Test**, then save.

![Settings → Connections (23), Featured bio-tools](images/08-connections.png)

The built-in agent discovers tools with `search_mcp_tools` and calls them with `use_mcp_tool`. Describe the database or goal; do not guess tool names. Connection changes apply to new sessions or the next idle-Agent rebuild.

MCP secrets live in the OS keyring (not SQLite). Shared API keys can also sit under **Settings → Credentials**.

CLI: `WISP_MCP_PKG=mcp_pubmed` (or any `mcp_<domain>`) selects one domain; default `mcp_bio` is the full catalog. `WISP_MCP_COMMAND` replaces the bundled catalog with an external stdio server.

## Plugins

**Settings → Plugins → Install plugin** accepts a local ZIP or an HTTPS release asset (SHA-256 required for remote). Install does not run package postinstall scripts.

Expand **Details** to see skills, MCP commands, checksum status and runtime. **Enable & use** / **Use in new session** starts a fresh conversation. Plugin skills show a Managed-by badge on the Skills page.

When a tool presents an MCP App, Wisp opens it as a center tab beside chat. Treat third-party plugins as having your user file permissions.

## Next

- [Bioinformatics Databases](Bioinformatics-Databases) — all 23 connectors and 247 tools
- [Interface Guide](Interface-Guide) — slash picker and commands
- [Browser](Browser) — `browser-use` needs the real Chrome bridge
- [Configuration](Configuration) — credentials for SCIMaster / OpenAlex / NCBI
