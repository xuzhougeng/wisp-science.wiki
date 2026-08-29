*[English](Remote-Access) · 简体中文*

# 远程接入

**设置 → 远程接入** 把飞书、微信或 StickS3 接到工作区 Agent。每种接入都默认关闭，凭据互相独立。密钥只进操作系统钥匙串。

这一页上头还有 **Manual project sync**：只有你按 **Sync now**、并且项目里没有正在跑的任务时才会同步。后端可以是自建中继（URL + 钥匙串里的 bearer token），或网盘共享目录。

![远程接入：同步、飞书、微信、StickS3](images/09-remote-access.png)

桌面、飞书和微信共享一个「最后一条用户消息」会话。普通 IM 消息会进最近在这三个入口之一接收过用户消息的那个会话。只是点开看一眼，不会改路由。IM 机器人的第一条消息会在桌面当前项目里建会话，之后用斜杠命令切换。

## 飞书 / Lark — 所有者配对（v1.7.1）

这一行是 **Feishu bot**，副标题 Self-built app · official long connection。一开始是 **Not configured**。点开后用 **扫码创建应用**。先选飞书中国版或 Lark 国际版，扫码，在飞书打开的页面里做完企业自建应用。

已有应用也可以手填 App ID、App Secret，事件订阅选长连接并订阅 im.message.receive_v1，再开通收发消息和获取机器人信息的权限，然后启用。

**只有绑定的所有者能驱动轮次。** 扫码创建时如果飞书返回了 open_id，这个账号就是所有者。否则在这台电脑上确认待配对请求（**确认所有者** / **拒绝**），或手填 open_id 再绑定。第一个给机器人发消息的人不会被自动设成所有者。

v1.7.1 的强制审批：飞书轮次里的写入、编辑、执行类工具，即使桌面默认允许（包括 Full Permission），也仍会在**桌面端**弹审批。飞书不能打开 Full Permission，也不能写下持久放行规则。

## 微信（iLink）

这一行是 **WeChat bot (iLink)**，副标题 Personal 1:1 messages · QR code binding。一开始是 **Not bound**。点 **扫码绑定**。扫码的账号成为 owner。只处理这个账号的一对一消息，群消息会被忽略。服务器报过期时通道会自己停掉，需要重新扫。

一轮还在跑的时候可以用 `/approval`、`/approve <编号>`、`/reject <编号>`、`/stop`。远程批准的意思就是一次。微信这边打不开 Full Permission。

## 两边通用的斜杠命令

设置页上写了 `/status`、`/project`、`/session`、`/new`。另外还有 `/stop`、`/help`。v1 只收纯文本（微信语音会转成文字）。

## StickS3

**StickS3 Device Bridge** — Physical pet · authenticated status polling。只能读最小化宠物状态，不能提交 Prompt、跑工具或批准操作。

## 接下来

- [配置](Configuration-zh) — 钥匙串和权限
- [界面指南](Interface-Guide-zh) — Full Permission 只在桌面
