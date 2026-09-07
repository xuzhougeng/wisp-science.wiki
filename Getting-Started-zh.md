*[English](Getting-Started) · 简体中文*

# 快速开始

## 安装

从 [GitHub Releases](https://github.com/xuzhougeng/wisp-science/releases) 下载。安装包已内置 34 个技能和原生科研 catalog，发行版是自包含的。

| 平台 | 安装包 |
|---|---|
| Windows | 已签名 MSI / NSIS。需要 WebView2 Runtime（Windows 10/11 通常自带，安装器在缺失时会去装）。 |
| macOS | 已签名并公证的 `.dmg`（Apple Silicon + Intel）。用系统 WebKit。 |
| Linux | `.deb` / AppImage（x86_64 + aarch64）。 |

应用内更新同样走签名。Windows 代码签名由 SignPath 提供。

## 第一次打开 —— 不用 API Key

1. 打开应用。项目页上有一个内置的 **示例** 项目：完整的 RNA-seq 轨迹，不用配模型也能看。
2. 示例项目**只读**：不能新建会话，也不能发消息。用来看跑完的样子。
3. 然后建自己的项目，再加模型。

![项目首页，含内置演示](images/01-home.png)

## 加一个模型

打开任意项目，进入 **设置 → 模型**。

如果用 **Kimi**、**GLM**、**DeepSeek**、**Kimi Coding** 或 **GLM Coding**，点页面上的 **快速配置：**，再补全模型 ID 和 API Key。

![模型列表](images/03-models.png)

列表上的按钮是 **Add API access**。上面是共用的 Base URL 和 API key，下面每张卡片有 Protocol、Model ID、Display name 和图片能力勾选。

1. **提供商** — OpenAI 兼容、OpenAI Responses API 或 Anthropic。
2. **API 地址** — 服务商给的基础地址。不要自己追加 `/v1`、`/chat/completions`、`/responses` 或 `/v1/messages`，Wisp 会补路径。
3. **显示名称** — 只影响选择器，比如 `实验室 DeepSeek`。
4. **模型 ID** — 必须和 API 实际接受的名字一致。
5. **最大输出 tokens / 上下文窗口** — 目录里认识的模型会自动带出文档上限。
6. **API 密钥** — 进操作系统钥匙串，不进 SQLite。

点 **验证**，成功后再 **保存**。回到会话，在发送按钮左侧选出这个模型。

![Add API access](images/04-model-edit.png)

Codex / Claude Code 不是 HTTP 模型。到 **设置 → 模型 → ACP Agents** 添加。见[配置](Configuration-zh)。

## 建项目，直接问

项目 = 一个目录 + 它自己的会话、Python/R 环境、产物和研究图谱。指向一个真实的工作目录。

可以这样说：

- *"读一下 `data/counts.tsv`，给我看文库大小的分布"*
- *"找一下这个基因的近期文献，哪些是真能复现的"*
- *"帮我配一下本地环境"*

`local-env-setup` 会引导 **uv / Python**（`.wisp/python/.venv`）、给 `bear-*` 文献技能用的 **Node + `scimaster-cli`**，以及 **pixi**。**R 要自己装：** PATH 上要有 `Rscript`，环境里要有 `jsonlite`。Wisp 永远不会自动安装 R 包。

## 东西存在哪

| 什么 | 存在哪 |
|---|---|
| 项目、会话、产物、设置 | 你磁盘上的 SQLite |
| API Key、SSH 密码、频道密钥 | 操作系统钥匙串——**不进**数据库 |
| 内置技能 | `skills/`（34 个 `SKILL.md` 包），已打进安装包 |
| 内置科研检索 | 进程内原生 `mcp_bio` catalog：23 个连接器、247 个工具。在 **设置 → 连接** 开关各域。 |
| Python 虚拟环境 | 项目里的 `.wisp/python/.venv` |

## 接下来

- [配置](Configuration-zh) — 设置页地图、ACP、凭据
- [执行环境](Execution-Contexts-zh) — SSH 主机和 Run
- [技能](Skills-zh) — 34 个内置工作流
- [科研数据库](Bioinformatics-Databases-zh) — 23 个 MCP 连接器、247 个工具
- [界面指南](Interface-Guide-zh) — 输入框、斜杠命令、轨迹
