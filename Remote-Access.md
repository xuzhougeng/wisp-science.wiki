*English · [简体中文](Remote-Access-zh)*

# Remote Access

**Settings → Remote Access** connects Feishu, WeChat, or a StickS3 device to the workspace agent. Each method stays opt-in and has its own security boundary. Secrets go in the OS keyring.

The same page also holds **Manual project sync**: sync runs only when you press **Sync now** and the project has no active task or run. Backend can be a self-hosted relay (URL + bearer token in the keyring) or a shared cloud-drive folder.

![Remote Access: sync, Feishu, WeChat, StickS3](images/09-remote-access.png)

Desktop, Feishu and WeChat share one **last-message session**. An ordinary IM message goes to whichever session last accepted a user message on any of those three surfaces. Viewing a session does not change the route. For IM bots, the first message creates a session in the desktop active project; slash commands switch it later.

## Feishu / Lark — owner pairing (v1.7.1)

The row is **Feishu bot** — Self-built app · official long connection. Status starts as **Not configured**. Open the row and use **Create by QR code**. Choose **Feishu China** or **Lark International**, scan, and finish the self-built-app setup on the page Feishu opens.

An existing app can be pasted in: App ID, App Secret, long-connection subscription to im.message.receive_v1, plus message send/receive and bot-info permissions. Then enable the bot.

**Only the bound owner can drive turns.** Scanning to create the app binds that account when Feishu returns an open_id. Otherwise confirm a **Pending owner pairing** on this computer (**Confirm owner** / **Reject**), or paste an open_id and **Bind owner**. The first person to message the bot is **never** made owner automatically.

v1.7.1 **force-approval**: write / edit / shell tools from a Feishu turn still pop an approval on the **desktop**, even if the desktop policy is Allow — including Full Permission. Feishu cannot grant Full Permission or persistent allow-rules. If CardKit permissions are missing, Wisp falls back to a plain-text final reply.

## WeChat (iLink)

The row is **WeChat bot (iLink)** — Personal 1:1 messages · QR code binding. Status starts as **Not bound**. Click **Scan to bind**. The scanning account becomes owner. Only that account 1:1 messages are handled; group messages are ignored. When the server reports the session expired, the channel disables itself — scan again.

A WeChat turn that hits a native confirmation or an ACP permission request gets a one-time code. During a running turn:

| Command | What it does |
|---|---|
| `/approval` | List pending requests again |
| `/approve <code>` | Allow this action once |
| `/reject <code> [reason]` | Reject, optional reason |
| `/stop` | Cancel the shared session running turn |

Codes are single-use. Remote approval means **once**. **Full Permission** and persistent grants cannot be enabled from WeChat.

## Shared slash commands

The Remote Access page lists `/status`, `/project`, `/session`, `/new`. Also: `/stop`, `/help`. v1 input is plain text (WeChat voice arrives as a transcript).

## StickS3

**StickS3 Device Bridge** — Physical pet · authenticated status polling. It can only read minimal pet state. It cannot submit prompts, run tools, or approve actions.

## Next

- [Configuration](Configuration) — keyring and permissions
- [Interface Guide](Interface-Guide) — Full Permission is desktop-only
