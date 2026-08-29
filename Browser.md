*English · [简体中文](Browser-zh)*

# Browser

Wisp drives **your existing Chrome / Chromium profile**. It does not start a temporary automation browser. Cookies, logins, extensions and fingerprint stay as they are.

## Settings → Browser

**Settings → Browser** exists in v1.7.1:

- **Open browser automatically** — on by default. If a browser tool needs Chrome and it is not running, Wisp starts your existing profile so the extension can reconnect. Turn it off to launch the browser yourself.
- **Automatically close browser tabs** — off by default. Wisp records tabs it opened this turn. When on, those tabs close at end of turn. When off, a confirmation lists them; uncheck any to keep, then **Close selected** or **Keep all**.
- **Blocked hosts** — that host and its subdomains are refused before open/navigate, with the reason you typed.
- **Preferred hosts** — a hint for literature-style tasks; other sites still open.

Lists are global. A host matches itself and all subdomains. This is host filtering, not content moderation.

![Settings → Browser](images/06-browser.png)

## Install the bridge

Ask in chat: configure the browser. The agent calls read-only browser_setup and reports the exact browser-extension folder on this install.

1. Open chrome://extensions in the profile Wisp should use.
2. Enable Developer mode.
3. Load unpacked and select that browser-extension folder itself.
4. Open the extension popup. It should say Connected to Wisp.

After upgrading Wisp, click Reload on the extension card. If disconnected, live retrieval fails closed. Chat shows This answer has no live web results. **Set up browser** copies the path; after you connect, **Retry after connecting**.

## Protocol v2 — shared vs workspace

The extension speaks Protocol v2. Shared Chrome reconnects to ws://127.0.0.1:18765. Workspace Chrome uses a dedicated profile on 18766. Run only one bridge on 18765 at a time.

## Agent tools

| Tool | Role |
|---|---|
| browser_setup | Status, extension path, URL filter lists. No page content. |
| web_scan | List tabs, extract text, or a compact snapshot. Waits for document complete. |
| web_open_tab | Open HTTP(S). Blocked hosts are refused first. |
| web_execute_js | Run JS (or a single CDP method) in the selected tab. |
| web_screenshot | Viewport JPEG, read by the configured vision model. |
| web_agent_send / web_agent_wait / web_agent_read | One-shot send / wait / read on an already-logged-in in-browser chat: chatgpt.com, gemini.google.com, google.com with udm=50 (Google AI Mode). |

Browser tools normally need an approval card. **Full Permission** auto-approves them for that conversation.

## CAPTCHA handoff

When web_scan sees an Are you a robot page and a prompt to confirm you are human, the agent must stop and ask you to finish the challenge in the visible tab. Wisp does not click, solve, or bypass CAPTCHAs. chrome://settings and native Open/Save dialogs are out of reach.

## Next

- [Skills](Skills) — browser-use
- [Interface Guide](Interface-Guide) — approvals and Full Permission
