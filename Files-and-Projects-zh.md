*[English](Files-and-Projects) · 简体中文*

# 文件与项目

## 文件面板

右侧 **Files** 页浏览当前项目。**File location** 默认是 **This project**。工具栏：**New file**、**New folder**、**Refresh**、**Select**。右键重命名或删除。名字里不能有路径分隔符；已有条目不会被覆盖。删非空文件夹会再确认。右键文件夹可以把它的路径加进对话。

把 **文件位置** 切到已探测的 SSH 主机，会打开远端用户的 home：

- 输入绝对路径或 `~/...` 回车
- 回上一级 / 进子目录
- 看非隐藏文件名和大小
- **上传**（或拖文件）到当前远端目录 — 一条 `file_transfer` Run；已有远端路径不会被覆盖
- 右键 **下载**，走系统保存对话框

![文件面板](images/14-files.png)

文件面板不能在远端任意新建、改名、删除。预览有上限（文本大约 1 MiB / 8000 行）。远端 PDF 和 Office 用和本地一样的校验；过大或不安全的包会被拒绝。

## 项目 ZIP 和原地打开

把项目搬到另一台机器，有两种做法：

**导出 ZIP** — **文件 → 导出当前项目**，或项目卡片上的下载箭头。先等 Agent 轮次、ACP、运行时写入和 Run 都结束。Wisp 生成 `wisp-project-<name>.zip`，清单校验通过才发布最终文件。进度还在跑时，不要去拷那个临时包。

**导入 ZIP** — 项目页点 **导入项目**，选 ZIP，再选一个新的本地父目录。Wisp 会建项目目录并校验清单。进度在右下角，期间还能用别的项目。

![导入项目](images/16-import-project.png)

![导出当前项目](images/17-export-project.png)

**原地打开文件夹** — **导入项目 → 打开文件夹（不复制）**。登记你已经拷好或 clone 好的目录。另一台机器 SQLite 里的会话历史**不会**跟着普通文件夹回来；那些记录要走 ZIP。

ZIP 里有工作区普通文件，以及项目拥有的会话、产物、Run、计划、溯源和研究图谱。

**故意不带的：**

- API Key 和其他钥匙串密钥
- 全局设置和模型 profile
- SSH / WSL 执行环境配置
- 可恢复的 ACP 进程 / 会话绑定

导入时仍显示为活动的任务会标成 `lost`。同一台设备重复导入相同项目 ID 会被拒绝。符号链接只记在清单里，不会跟着走。

经常换机器，**设置 → 远程接入** 里有 **Manual project sync**（**Sync now**）。没有后台偷跑。

## 会话 ZIP

在会话上右键选 **Export session**。搬走的是一条对话，不是整个工作区。同一菜单还有 **Copy to another project...** 和 **Move to another project...**。

![会话右键菜单](images/15-session-menu.png)

## 导入 Codex / Claude

**编辑 → 导入 Codex 会话** 默认扫 `~/.codex/sessions`。

**编辑 → 导入 Claude Code 会话** 默认扫 `~/.claude/projects`。

在 **来源** 里选本地、已登记的 WSL 或 SSH 主机，预览一条会话，再 **导入** 或 **全部导入**。导入后进 `codex` / `claude` 分组。再次导入会快进没被改过的线程，不会覆盖你已经在 Wisp 里续写的会话。

导入的是会话内容，不会带上 Codex/Claude 的登录、模型、MCP 或进程状态。

## 删除项目

项目卡片上的 **删除** 有两个选项：

- **仅从 Wisp 移除** — 删元数据，磁盘上的目录留下
- **删除项目及本地数据** — 第二次警告会写出确切路径；**确认永久删除** 会禁用五秒

第二次对话框按 Esc 回到第一次。再按 Esc 取消。

## 接下来

- [执行环境](Execution-Contexts-zh) — SSH 浏览、上传、清理
- [配置](Configuration-zh) — 模型和凭据（不在 ZIP 里）
