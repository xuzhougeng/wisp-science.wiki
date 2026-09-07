*[English](Home) · 简体中文*

# Wisp Science

**开源、本地优先的 AI 科研工作台。**

WISP — *Workspace for Intelligent Scientific Practice*（面向智能科研实践的工作空间）。

检索文献、运行 Python 与 R、查询约 80 个科学数据库，把图、Run、判断和稿件留在同一个项目里。数据、会话和凭据都在你自己的机器上。

模型你自己选。数据留在本地。

![首页：示例项目、Workspace、导入项目、+ New project](images/01-home.png)

> **本地优先是字面意思。** 项目、会话、产物和设置存在你磁盘上的 SQLite 里。API Key、SSH 密码、App Secret、MCP Token 只进操作系统钥匙串，**不进那个数据库**。除了你配置的模型服务商，以及你明确查询的数据库之外，没有任何东西被上传。

## 从这里开始

| 你想… | 看 |
|---|---|
| 装上并打开内置演示 | **[快速开始](Getting-Started-zh)** |
| 认清设置页，加上模型 / ACP | **[配置](Configuration-zh)** |
| 注册 SSH/WSL、提交 Run、传文件、清理 | **[执行环境](Execution-Contexts-zh)** |
| 浏览文件、导出/导入项目、导入 Codex/Claude | **[文件与项目](Files-and-Projects-zh)** |
| 用内置技能、MCP 生信工具、插件 | **[技能](Skills-zh)** · **[科研数据库](Bioinformatics-Databases-zh)** |
| 控制你自己的 Chrome | **[浏览器](Browser-zh)** |
| 输入框、斜杠命令、轨迹、分享 | **[界面指南](Interface-Guide-zh)** |
| 配对飞书 / 微信 | **[远程接入](Remote-Access-zh)** |

## 你可以用它做什么

**能真正干活的 Agent。** 接入 OpenAI 兼容或 Anthropic 模型，也可以通过 ACP 驱动 Codex / Claude Code。Agent 读写项目文件、执行 shell，并按需加载 Skills（`SKILL.md`），不会把目录塞进提示词。默认走审批门控，需要时再开 **Full Permission**。

**从笔记本到远程服务器。** 持久化 Python / R 内核，变量在同一会话内跨 cell 与轮次保留；每个会话拥有独立内核。本地、WSL、SSH 主机注册一次即可探测硬件、提交带实时日志的长 **Run**。密钥只进系统钥匙串。

**为科研而生。** 通过原生 `mcp_bio` catalog（23 个连接器、247 个工具）访问 PubMed、GEO、UniProt 等约 80 个数据库。离线预览 notebook、PDF、Office 和图片。探索分支试方向而不改主线。出版工作区把稿件修订冻成证据胶囊。

**会记忆的工作台。** 重启后完整历史还在。一键撤销某一轮的文件改动。`@` 附加产物与运行时，`#` 检索已保存会话，`/` 套用 skill。加密手动同步与项目迁移——绝不在后台偷跑。

## 两种运行方式

- **桌面应用**（Tauri + WebView）——本 wiki 描述的完整界面。
- **命令行**（安装后的 `wisp-science`，或源码里的 `cargo run -p wisp-cli`）——同一套 agent 循环、同一批技能、同样的 Python/R REPL，没有窗口。

## 项目链接

- 仓库：<https://github.com/xuzhougeng/wisp-science>
- Releases：<https://github.com/xuzhougeng/wisp-science/releases>
- 主页：<https://wispscience.com/>
- 许可证：AGPL-3.0-only（第三方条款见仓库及 `skills/` 下的 `THIRD_PARTY_LICENSES.md`）

---

*本 wiki 对应 Wisp Science **v1.9.0**。技能页和科研数据库页与内置 `skills/` 目录、原生 `wisp-bio` catalog 对齐。凡是涉及边界或已知限制的地方，都会直接写出来。*
