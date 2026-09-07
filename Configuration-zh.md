*[English](Configuration) · 简体中文*

# 配置

侧栏齿轮打开 **设置**。v1.7.1 的导航是这些：

| 导航 | 做什么 |
|---|---|
| **常规**（设置首页） | 语言、工作区目录、打开时恢复上次对话、发送/换行快捷键、桌面通知、划词快捷动作、检查更新 |
| **对话** | 长会话自动压缩、输出截断后继续、代理 |
| **外观** | 主题、字体、**自定义主题** CSS |
| **宠物** | 可选陪伴 |
| **模型** | HTTP 模型，以及旁边的 **ACP Agents** 页 |
| **快捷动作** | 划词菜单里绑定工作流的动作 |
| **工作流** | 可复用的多步流程 |
| **专家** | 保存下来的 Agent 人设 |
| **记忆** | 项目记忆和全局习惯 |
| **技能** | 启用/停用、**添加技能**、**重新加载技能** — 见[技能](Skills-zh) |
| **插件** | 功能插件 / MCP App |
| **浏览器** | 自动打开、自动关标签、禁用/优先名单 — 见[浏览器](Browser-zh) |
| **连接** | 原生 `mcp_bio` 连接器（23 个域）+ 自定义 MCP — 见[科研数据库](Bioinformatics-Databases-zh) |
| **远程接入** | 手动项目同步、飞书 / 微信 / StickS3 — 见[远程接入](Remote-Access-zh) |
| **凭据** | 服务密钥，只进系统钥匙串 |
| **权限** | 记住的允许（一次性批准不会出现在这里） |
| **环境** | 本地 / WSL / SSH — 见[执行环境](Execution-Contexts-zh) |
| **存储** | 数据目录和磁盘占用 |
| **用量** | 按工作区看 token |

![v1.7.1 的设置页](images/02-settings.png)

也可以直接在对话里说「字再大一点」「改成深色」「这个项目占多少空间」，Agent 会用 `configure` 改。API Key、模型、工作区目录和代理仍然只在设置里改。

![模型总览](images/03-models.png)

## 模型 和 ACP Agents

**设置 → 模型** 有两个页签。

**模型** 是 Wisp 内置 Agent 用的 HTTP API（OpenAI 兼容、OpenAI Responses、Anthropic）。**快速配置：** 提供 Kimi / GLM / DeepSeek / Kimi Coding / GLM Coding。列表按钮是 **Add API access**（共用 Base URL 和密钥，再加每张模型卡片）。

![Add API access 表单](images/04-model-edit.png)

**ACP Agents** 是本机上的外部进程（Codex、Claude Code 等），走 Agent Client Protocol。不要把 ACP 启动命令填进 HTTP 模型那一行。

前置：装好 Node.js，底层 Agent 已经登录，再装 ACP adapter（`npx -y @agentclientprotocol/codex-acp` 或 `@agentclientprotocol/claude-agent-acp`）。直接填 `codex` / `claude` / `claude -p` 不行。

点 **添加 ACP Agent**。填 **Label**、**Command**（只填可执行文件，例如 `npx`，Windows 常用 `npx.cmd`）、**Arguments**（一行一个参数）。**保存**，再 **测试连接**。如果是终端登录，Wisp 会在集成终端里打开 adapter 声明的命令；你在终端里登录完，再测一次。

![ACP Agent 列表](images/18-acp.png)

输入框左侧的模型选择器会同时列出 HTTP 模型和 ACP。已有消息的会话切到 ACP 时，草稿会留下来，并新开一个空的 ACP 会话。

## 凭据和钥匙串

**设置 → 凭据** 管内置条目（OpenAlex、InfiniSynapse、SCIMaster、NCBI）和自定义凭据。密钥只进操作系统钥匙串，不进项目 SQLite。已保存的字段显示 **已配置**；留空会保留原值。

![凭据](images/10-credentials.png)

**添加凭据** 要填服务名称、Skill/MCP 实际读取的环境变量（例如 `METASO_API_KEY`）、以及值。自定义凭据只会注入新启动的本地 Python 和 MCP 进程，不会自动拷到 WSL/SSH。模型 API Key 请写在对应的模型 profile 里。

## 其他页一笔带过

- **外观** — 主题、界面/等宽字体，**导入 CSS** / **清除** 做自定义主题。可以让 `custom-theme` 技能写好 `theme.css` 再导入。
- **记忆** — 确认后的项目笔记在 `.wisp/memory`；全局习惯在应用数据库。不点确认就不会保存。
- **插件** — **安装插件** 支持本地 ZIP，或带 SHA-256 的 HTTPS 资源。按项目启用。见[技能](Skills-zh#插件)。
- **权限** — 撤销已记住的会话/项目/全局允许。
- **存储 / 用量** — 数据库在哪、token 用了多少。

## 接下来

- [执行环境](Execution-Contexts-zh) — 环境和 Run
- [远程接入](Remote-Access-zh) — 飞书 / 微信
- [浏览器](Browser-zh) — 设置 → 浏览器 和扩展
