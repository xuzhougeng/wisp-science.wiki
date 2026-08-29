*[English](Browser) · 简体中文*

# 浏览器

Wisp 控制的是**你现有的 Chrome / Chromium 用户资料**。不会另起一套临时自动化浏览器。登录态、Cookie、扩展和指纹都还在。

## 设置 → 浏览器

v1.7.1 里有 **设置 → 浏览器**：

- **自动打开浏览器** — 默认开。浏览器工具需要 Chrome 而它没在跑时，Wisp 会启动你现有的用户资料，让扩展重新连上。想自己开浏览器就关掉。
- **自动关闭浏览器标签页** — 默认关。Wisp 只记本轮它打开的标签。打开后，一轮结束就关这些标签。关掉时会弹出确认；取消要留下的，再点 **关闭所选** 或 **全部保留**。
- **禁用名单（Blocked hosts）** — 该域名及其子域在打开或跳转前被拒绝，并带上你填的原因。
- **优先名单（Preferred hosts）** — 给文献检索这类任务的提示；不阻止打开名单外的网站。

名单全局保存。填写域名即可匹配其自身和所有子域。这是按域名过滤，不是内容审核。

![设置 → 浏览器](images/06-browser.png)

## 安装桥接扩展

在对话里说「配置浏览器控制」。Agent 会调用只读的 browser_setup，回报这台机器上准确的 browser-extension 文件夹路径。

1. 在 Wisp 要用的那个 Chrome 资料里打开 chrome://extensions。
2. 打开开发者模式。
3. 加载未打包的扩展程序，选那个 browser-extension 文件夹本身。
4. 打开扩展弹窗，应显示 Connected to Wisp。

升级 Wisp 之后，在扩展卡片上点一次重新加载。没连上时，联网检索直接失败。对话里会出现「本次回答未包含任何联网检索结果」。点 **一键安装引导** 会复制路径；连上后再点 **连接后重试**。

## Protocol v2 — 共享和工作区

扩展走 Protocol v2。共享 Chrome 连 ws://127.0.0.1:18765。工作区 Chrome 用独立资料，端口 18766。18765 同一时间只跑一个桥。

## Agent 工具

browser_setup 只报状态和路径。web_scan / web_open_tab / web_execute_js / web_screenshot 操作真实标签。web_agent_send / web_agent_wait / web_agent_read 用于已经登录的页内聊天：chatgpt.com、gemini.google.com、带 udm=50 的 google.com（Google AI Mode）。

浏览器工具通常仍要审批卡。当前会话开了 **Full Permission** 会自动批准。

## 验证码交接

web_scan 看到「Are you a robot」并且要你确认是真人时，Agent 必须停下来，让你在当前可见标签里自己过关。Wisp 不会点、解或绕过 CAPTCHA。chrome://settings 和系统的打开/保存对话框也不在桥的范围内。

## 接下来

- [技能](Skills-zh) — browser-use
- [界面指南](Interface-Guide-zh) — 审批和 Full Permission
