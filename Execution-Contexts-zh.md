*[English](Execution-Contexts) · 简体中文*

# 执行环境

**执行环境** 是 Wisp 能跑代码的地方：**本地**（一直在）、**WSL**、或 **SSH**。主机在 **设置 → 环境** 里管。某个*会话*能不能用这台机器，是另一回事——输入框里的 **计算** 菜单。

## 添加并探测主机

点 **添加 SSH 主机**，填写：

1. **名称** — 对话里看到的名字，比如 `gpu-lab`。
2. **主机地址（HostName）**、**用户**、**端口**。
3. **认证** — 优先密钥 / agent。密钥文件只填本机路径（`~/.ssh/id_ed25519`）。Wisp 不会把私钥内容拷进 SQLite。
4. 可选：给 Agent 的说明（调度器、分区、module、conda）。

先点 **测试连接**，通过后再添加。回到列表执行 **探测环境**，让 Wisp 记下操作系统、CPU、GPU、Python、R、SLURM。远端解释器不在默认 PATH 时，再用 **配置运行时解释器**。

也可以 **一键导入 ~/.ssh/config 全部主机**，导入后仍建议逐台探测。Windows 上 **导入 WSL** 会登记已安装的发行版。

![环境：Local 和已探测的 local-lab](images/05-environments.png)

没探测过的主机不能用。这个门过不去。

**项目 ZIP 不会带走 SSH 配置和密钥。** 换电脑后要重新添加并探测。

## 计算菜单和默认星标

注册服务器不等于每个会话都能用。打开 Agent 菜单的 **计算环境**，把主机附加到*当前*会话。

点某一行右侧的星标，把它设为**默认**分析环境（行内出现 **默认** 徽章）。之后 `python` / `r` 不传 `context_id` 就会在默认环境跑，而不是本机；第一次用时也会自动加入当前会话。要本机就显式传 `local`。再点一次星标取消。

## 能活过对话的 Run

长任务走结构化 **Run**（`run_in_context`），不要用阻塞的 shell：

- **断线也还在。** 合上笔记本，活继续跑。
- 进度**不经过模型。** `monitor_run` 推实时卡片，不花 token。
- `get_run` / `cancel_run` 查状态或停掉。

每个会话有自己的 Python/R 内核。并行会话不共享内存状态。

![计算菜单里带星标的 SSH 主机](images/12-compute.png)

`shell` 里的自由 `ssh`、`scp`、`rsync -e ssh` **是禁用的**。远程活一律走已注册的别名。

## 文件传输

`transfer_between_contexts`（以及文件面板的 **上传**）会生成一条持久化的 `file_transfer` Run。

| `route` | 怎么走 |
|---|---|
| **auto** | 已有验证过的 A→B 信任边就直连，否则中继 |
| **direct** | 必须有验证过的边。在 A 上跑；优先 rsync，否则 scp |
| **relay** | 先下到本机私有临时目录，再用 B 自己的凭据上传 |

信任（`configure_ssh_trust`）每次都要你批准。私钥不会离开 A。

已有目标路径不会被覆盖。进度在输入框的传输托盘里。

在 **文件** 面板选 SSH 环境、打开目录，点 **上传** 或把文件拖进去。同一类 Run，不需要 Agent。见[文件与项目](Files-and-Projects-zh)。

## 运行结果与清理

Run 结束后，**Run results & cleanup** 可以：

- **Download selected** — 把勾选的产物拉回来
- **Delete selected** — 删掉勾选的远端文件
- **Clean entire workspace** — 清掉这次 Run 的远端工作区

对话框标题是 **Run results & cleanup**。按钮：**Download selected**、**Delete selected**、**Clean entire workspace**。

太大没拉回来的文件会留在账本里当远端产物。在设置里删掉这台 SSH 主机后，那些 URI 会标成 **source-discarded**。

## 连通性闸门

探测、上传或启动失败后，这台主机上会开一道闸：后续托管操作会立刻失败，**不再碰服务器**。修好连接，再手动探测一次。没有自动重试——避免把你锁在集群外面。

批量 SSH/SCP 一律打开 OpenSSH `IdentitiesOnly`。用了非默认 agent 密钥，就要在 Wisp 或 SSH config 里写明 `IdentityFile`。

## 终端

在环境上 **打开终端** 会在底部停靠一个真 PTY（本机 shell、`wsl.exe` 或 OpenSSH）。终端是给你人用的；Run 才是可恢复的活。滚动缓冲不进 SQLite。

## 接下来

- [文件与项目](Files-and-Projects-zh) — 文件面板、ZIP、排除项
- [技能](Skills-zh) — `remote-compute-ssh`、`probe-compute-environment`、`compute-env-setup`
