*[English](Skills) · 简体中文*

# 技能

**技能** 是一份 SKILL.md 包装——说明、约定，有时还有脚本。请求对上了，Agent 就会加载。v1.7.1 内置 **34** 个技能目录。设置页标题写着 **34 visible · 34/34 enabled**。

用自然语言描述任务就行。也可以给下一轮指定技能：在输入框打 /，选一个。这个芯片只约束这一轮，不会改项目配置。

![斜杠选择器](images/13-slash.png)

## 设置 → 技能

**设置 → 技能** 列出所有发现到的技能，带范围和源路径。

- **Add skill** — 从 SKILL.md、技能文件夹或 ZIP 安装/更新全局技能。
- **Reload skills** — 不用重启就能重扫。新发现的默认启用；你关掉的仍关掉。
- **Enable visible** / **Disable visible** — 按当前筛选批量开关。
- 只属于当前项目的技能放 <项目>/.wisp/skills/<名字>/SKILL.md，再点 Reload skills。
- 这里只能删全局技能。插件技能在插件卡片上管。
- 改动自动保存，对新会话生效。

![技能页，34 个已启用](images/07-skills.png)

同名优先级：bundled，然后 project，然后 global，然后 extra（WISP_SKILLS_PATH），然后 plugin。插件不会覆盖同名的宿主技能。

## 34 个内置技能

### 文献

这些技能检索真论文，绝不编造引用。检索走 scimaster-cli（由 local-env-setup 安装）。

| 技能 | 干什么 |
|---|---|
| `bear-support` | 这句话有哪些真文献撑着？ |
| `bear-counter` | 审稿人会拿什么打它？ |
| `bear-review` | 正反一起看 |
| `bear-scoop` | 这个 idea 是不是已经有人做了？ |
| `bear-propose` | 立项前：撞车、安静区支撑、挑战 |
| `bear-map` | 围着一个词画概念图，节点锚定真论文 |
| `bear-trace` | 这个问题怎么演化到今天 |
| `bear-onboard` | 快速入门一个陌生领域 |
| `literature-review` | 多源综述；每条引用都来自当场检索 |
| `audit-biomedical-paper-evidence` | 审你提供的论文：图、机制、因果、边界 |

### 文档、图、写作

| 技能 | 干什么 |
|---|---|
| `figure-composer` | 投稿级拼图 |
| `figure-style` | 可读性规则；画图前先加载 |
| `figure-duplicate-audit` | 查重用或空洞的 panel |
| `journal-club-ppt` | 论文 PDF 做成组会 PPT |
| `paper-narrative` | 判断并改稿件叙事 |
| `pdf-explore` | 必须读附件 PDF 才能答的问题 |
| `indication-dossier` | 有来源的适应症卷宗 |
| `social-note` | 可粘贴的小红书 / 微信 / 推文 |
| `word-zotero-citations` | Word 里的动态 Zotero 引用 |
| `distill-concept-books` | 把方法类书蒸馏成任务技能 |

### 环境和算力

| 技能 | 干什么 |
|---|---|
| `local-env-setup` | 引导 uv/Python、Node + scimaster-cli、pixi |
| `compute-env-setup` | 在选定环境上搭可复现的 Python / R |
| `probe-compute-environment` | 探测已注册主机 |
| `remote-compute-ssh` | 可恢复的 SSH Run |
| `pixi-environment-builder` | 创建或调试 pixi 环境 |
| `public-data-access` | 规划 GEO / SRA / TCGA 等公共数据拉取 |
| `singlecell-qc` | 人在回路的 scRNA-seq QC |

### 扩展和其他

| 技能 | 干什么 |
|---|---|
| `customize` | 做一个专家或项目本地技能 |
| `skill-creator` | 编写、校验、评估技能 |
| `self-awareness` | Wisp 真正的工具面 |
| `custom-theme` | 按文档变量写 theme.css |
| `browser-use` | 驱动真实 Chrome |
| `analysis-workflow` | 把多步分析收成可复现模块 |
| `agent-infini` | InfiniSynapse CLI |

v1.7.1 没有内置 GPU 生物大模型技能（alphafold2、openfold3、boltz 那些已经不在树里）。

## MCP — 设置 → 连接

公开数据库不是 24 个分开安装的 server。v1.7.1 打进来的是 **一个精选 bio-tools 包** 加上 **ketcher**。实机设置页标题是 **Connections (23)**，下列 BioMart、bioRxiv、Cancer Models 等精选条目，可逐个开关。侧栏能力行可能显示附近的 MCP 计数（例如 24 MCP），不要把它读成「24 个独立服务器」。

**设置 → 连接**：

- **Featured — Bundled Bio-Tools** — 内置包。在这里开关。
- **Add connection** — 自定义本地命令或远程 URL。
- **Approval scope**：Ask / Auto / Full（默认 Ask）。

![连接页，精选 bio-tools](images/08-connections.png)

内置 Agent 先发现工具再调用。说清数据库或目标就行。连接改动对新会话生效。密钥在操作系统钥匙串里。

## 插件

**设置 → 插件 → Install plugin** 可以选本地 ZIP，或带 SHA-256 的 HTTPS 资源。安装不会跑 postinstall。按项目启用。第三方插件拥有当前用户的文件权限。

## 接下来

- [界面指南](Interface-Guide-zh) — 斜杠命令
- [浏览器](Browser-zh) — browser-use 需要真实 Chrome 桥
- [配置](Configuration-zh) — SCIMaster / OpenAlex / NCBI 凭据
