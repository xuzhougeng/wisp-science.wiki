*[English](Interface-Guide) · 简体中文*

# 界面指南

三栏：左边会话，中间对话，右边是你自己拼的页签。窗口标题是 `wisp science — <项目>`。

![工作区：分享、上下文百分比、文件面板](images/11-workspace.png)

## 输入框

占位符：Ask anything — @ for artifacts, # for sessions, / for skills, Ctrl+K to search…

| 输入 | 作用 |
|---|---|
| `@` | 附加产物、文件、运行时 |
| `#` | 引用另一条会话 |
| `/` | 命令、技能和工作流 |
| `Ctrl+K` / `⌘K` | 搜索 |
| `Ctrl+P` / `⌘P` | 操作面板 |

Enter 发送，Shift+Enter 换行。打 `/` 打开选择器。选中技能会给下一轮加一个芯片。

![斜杠命令选择器](images/13-slash.png)

实机选择器里至少有 `/compact`、`/fork`、`/btw`、`/rewind`、`/review`、`/remember`。另外还有 `/context`、`/share`、`/skills`、`/files`、`/upload`、`/trajectory`、`/save-as-skill`。

`/share` 和顶栏铃铛左侧的分享按钮是同一个入口。PNG 按当前对话的 Markdown 渲染出图。

## Agent 选项

输入框旁的滑块图标。实机 v1.7.1 的行：

**Plan first**、**Full Permission**（只在桌面；飞书/微信开不了）、**Delegation**、**Completion**、**Auto-review**、**Analyze tool failures**、**Reviewer model**、**Memory**、**Specialist**、**Compute**（点星标设 Preferred；底下有 **Manage environments in Settings**）。

![计算子菜单](images/12-compute.png)

## 上下文用量、轨迹、分享

输入框附近有一个上下文百分比。点它或发 `/context`。快满时会提示压缩或新开对话。

分享按钮和铃铛之间的时间线图标（或 `/trajectory`）打开 **轨迹**。聊天界面不会被换掉。可以 **导出 HTML**。

## 侧栏和会话菜单

侧栏：**New session**、**Search**、**New group**、**Files**、**Research graph**、**Publication**、**Library**。底部能力计数例如 34 skills · 24 MCP · 0 mem。

右键会话：**Export session**、**Copy to another project...**、**Move to another project...**、Pin、Rename、Delete。

![会话右键菜单](images/15-session-menu.png)

收藏库跨项目保存代码、图和划线。版本不可变。
