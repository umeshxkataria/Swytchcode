# Slack Examples

Real commands. Real messages. Zero SDKs.

---

## Setup

```bash
swytchcode get slack
swytchcode login slack
```

For `swytchcode login slack` you need a **Bot Token** (`xoxb-`).

**Create a Slack app:**
1. Go to `api.slack.com/apps` → Create New App → From scratch
2. OAuth & Permissions → Bot Token Scopes → Add `chat:write`
3. Install to Workspace → Allow
4. Copy Bot Token (`xoxb-`) → paste when prompted

**Get your channel ID:**
- Open Slack → right click channel → Copy link
- ID is the last part starting with `C` (e.g. `C0B4J1N4KQC`)

---

## Send a Message

```bash
swytchcode add method chat.postmessage.chat.postmessage.create

swytchcode exec chat.postmessage.chat.postmessage.create \
  --param channel=C0XXXXXXX \
  --param text="your message here"
```

Note: Slack uses `--param` not `--body` (multipart/form-data).

Expected: `"ok":true`

---

## Send a Message with Emoji

```bash
swytchcode exec chat.postmessage.chat.postmessage.create \
  --param channel=C0XXXXXXX \
  --param text="🚀 v1.0.0 shipped. zero SDKs."
```

---

## Schedule a Message

```bash
swytchcode add method chat.schedulemessage.chat.schedulemessage.create

swytchcode exec chat.schedulemessage.chat.schedulemessage.create \
  --param channel=C0XXXXXXX \
  --param text="scheduled message" \
  --param post_at=1700000000
```

`post_at` is a Unix timestamp.

---

## Get Channel List

```bash
swytchcode add method conversations.list.conversations.list.list

swytchcode exec conversations.list.conversations.list.list
```

Use this to find channel IDs if you don't have them.

---

## Common Errors

**`missing_scope needed: chat:write:bot`**
→ Your Slack app needs `chat:write` scope. Go to `api.slack.com/apps` → OAuth & Permissions → Bot Token Scopes → Add `chat:write` → Reinstall app → re-run `swytchcode login slack` with new `xoxb-` token.

**`invalid_form_data`**
→ Use `--param` not `--body` for Slack.

**`channel_not_found`**
→ Use channel ID (starts with `C`) not channel name.
→ Also make sure your bot is invited to the channel: `/invite @YourAppName`
