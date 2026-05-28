# Swytchcode Playbook
> Everything a developer needs to go from zero to production with Swytchcode.

---

## Table of Contents

1. [What is Swytchcode](#what-is-swytchcode)
2. [Try it instantly](#try-it-instantly)
3. [Install the CLI](#install-the-cli)
4. [Initialize your project](#initialize-your-project)
5. [Find integrations](#find-integrations)
6. [Fetch and register tools](#fetch-and-register-tools)
7. [Execute](#execute)
8. [Login and credentials](#login-and-credentials)
9. [Workflows](#workflows)
10. [AI agents and MCP](#ai-agents-and-mcp)
11. [Runtime libraries](#runtime-libraries)
12. [Common errors and fixes](#common-errors-and-fixes)
13. [CLI reference](#cli-reference)

---

## What is Swytchcode

Swytchcode is an execution layer for API integrations.

Instead of your code calling APIs directly   you exec them. Swytchcode handles auth injection, retries, error formatting, and versioning. Your codebase has zero integration logic. Only execution.

**Without Swytchcode:**
```javascript
const { Octokit } = require('@octokit/rest')
const octokit = new Octokit({ auth: process.env.GITHUB_TOKEN })
const release = await octokit.repos.createRelease({
  owner: 'username',
  repo: 'myrepo',
  tag_name: 'v1.0.0',
  body: 'shipped',
})
```

**With Swytchcode:**
```bash
swytchcode exec repos.releas.create \
  --param owner=username \
  --param repo=myrepo \
  --body '{"tag_name":"v1.0.0","body":"shipped"}'
```

Same result. No SDK installed. No token managed manually.

---

## Try it Instantly

No account. No install. No setup.

```bash
npx swytchcode exec stripe.create_payment --demo
```

You'll get a real-shaped API response immediately. This is what one line actually feels like.

---

## Install the CLI

**Mac / Linux:**
```bash
curl -fsSL https://cli.swytchcode.com/install.sh | sh
```

**Verify:**
```bash
swytchcode --version
```

---

## Initialize Your Project

```bash
mkdir myproject && cd myproject
swytchcode init
```

This will ask you:
- Which editor you use (Cursor, Claude, Copilot, none)
- Whether you want sandbox or production mode

Choose **sandbox** while testing. Switch to **production** when ready to go live.

`init` creates:
- `.swytchcode/` directory
- `tooling.json`   your allow-list of registered tools
- Editor rules file (if you selected an editor)

---

## Find Integrations

**Search by intent (natural language):**
```bash
swytchcode discover "send a slack message"
swytchcode discover "create a github release"
swytchcode discover "charge a customer"
swytchcode discover "create a linear issue"
```

**Browse all 2000+ integrations:**
```bash
swytchcode search --all
```

**Search by name:**
```bash
swytchcode search slack
swytchcode search github
swytchcode search stripe
```

---

## Fetch and Register Tools

**Step 1   Fetch the integration bundle:**
```bash
swytchcode get github
swytchcode get slack
swytchcode get stripe
swytchcode get linear
```

**Step 2   See what methods are available:**
```bash
swytchcode list
```

**Step 3   Register the specific tool you need:**
```bash
swytchcode add method repos.releas.create
swytchcode add method chat.postmessage.chat.postmessage.create
swytchcode add method graphql.graphql.create
```

**Step 4   Verify everything is registered:**
```bash
swytchcode list tooling
```

Expected output:
```
Enabled Methods (tooling.json):
  chat.postmessage.chat.postmessage.create  slack.slack_web_api@2.0
  graphql.graphql.create  linear.linear_app_1_0_json@1_0
  repos.releas.create  github.github@1.1.4
```

---

## Execute

**Basic exec:**
```bash
swytchcode exec <canonical_id> --body '{"key":"value"}'
```

**With path params:**
```bash
swytchcode exec repos.releas.create \
  --param owner=yourusername \
  --param repo=yourrepo \
  --body '{"tag_name":"v1.0.0","name":"Release","body":"shipped"}'
```

**With form params (Slack):**
```bash
swytchcode exec chat.postmessage.chat.postmessage.create \
  --param channel=C0XXXXXXX \
  --param text="your message here"
```

**Preview before executing:**
```bash
swytchcode exec repos.releas.create --dry-run
```

**Explain what it will do:**
```bash
swytchcode exec repos.releas.create --explain
```

**Check the input schema before running:**
```bash
swytchcode info repos.releas.create
```

---

## Login and Credentials

Swytchcode stores credentials in your OS Keychain   never written to disk, never in your .env file.

**Login per integration:**
```bash
swytchcode login github
# Enter your GitHub Personal Access Token (classic, repo scope)

swytchcode login slack
# Enter your Slack Bot Token (xoxb-)

swytchcode login stripe
# Enter your Stripe Secret Key

swytchcode login linear
# Enter your Linear API Key
```

**GitHub token setup:**
1. Go to `github.com/settings/tokens`
2. Click **Tokens (classic)** → Generate new token
3. Select `repo` scope (full   top level checkbox)
4. Copy and paste when prompted

**Slack token setup:**
1. Go to `api.slack.com/apps`
2. Create app → From scratch
3. OAuth & Permissions → Bot Token Scopes → Add `chat:write`
4. Install to Workspace
5. Copy Bot Token (`xoxb-`) and paste when prompted

---

## Workflows

Workflows chain multiple tools in sequence. One exec fires all steps.

**Preview workflow steps:**
```bash
swytchcode plan shipit.release
```

**Install a workflow:**
```bash
swytchcode add workflow shipit.release
```

**Execute a workflow:**
```bash
swytchcode exec shipit.release \
  --body '{"version":"v1.0.0","message":"shipped"}'
```

---

## AI Agents and MCP

Swytchcode exposes all integrations as MCP tools   giving your AI agent access to 2000+ APIs instantly.

**Setup for Cursor:**
```bash
swytchcode init --editor=cursor
```

**Setup for Claude Code:**
```bash
swytchcode init --editor=claude
```

This writes the MCP config automatically. No restart required.

**MCP tools available to your agent:**
- `swytchcode_discover`   find integrations by intent
- `swytchcode_info`   get input schema for a tool
- `swytchcode_exec`   execute any registered tool

**Manual MCP server (HTTP):**
```
localhost:5476/sse
```

---

## Runtime Libraries

Use Swytchcode in your application code   not just the terminal.

**Node.js:**
```bash
npm install swytchcode-runtime
```
```javascript
import { exec } from 'swytchcode-runtime'

const result = await exec('repos.releas.create', {
  owner: 'yourusername',
  repo: 'yourrepo',
  tag_name: 'v1.0.0',
  body: 'shipped',
})
```

**Python:**
```bash
pip install swytchcode-runtime --break-system-packages
```
```python
from swytchcode import exec

result = exec('chat.postmessage.chat.postmessage.create', {
  'channel': 'C0XXXXXXX',
  'text': 'hello from python'
})
```

**Go:**
```bash
go get gitlab.com/swytchcode/go-runtime
```

---

## Common Errors and Fixes

**`canonical ID not found in any fetched integrations`**
```bash
# You need to fetch the integration first
swytchcode get <project_name>
swytchcode add method <canonical_id>
```

**`401 Requires authentication`**
```bash
# Your token isn't stored yet
swytchcode login <integration_name>
```

**`403 Resource not accessible by personal access token`**
```bash
# GitHub: your token doesn't have repo scope
# Go to github.com/settings/tokens → Tokens (classic)
# Regenerate with full `repo` scope checked
```

**`missing_scope` on Slack**
```bash
# Your Slack app needs chat:write scope
# Go to api.slack.com/apps → your app
# OAuth & Permissions → Bot Token Scopes → Add chat:write
# Reinstall to workspace → copy new xoxb- token
# swytchcode login slack
```

**`invalid_form_data` on Slack**
```bash
# Use --param instead of --body for Slack
swytchcode exec chat.postmessage.chat.postmessage.create \
  --param channel=C0XXXXXXX \
  --param text="your message"
```

**`No integrations found for project X`**
```bash
# That integration isn't published yet
# Search for alternatives
swytchcode search <similar_name>
```

**Demo mode only shows Stripe**
```bash
# Normal   demo mode only supports stripe
# Use --dry-run to preview without credentials
swytchcode exec <canonical_id> --dry-run
```

---

## CLI Reference

| Command | What it does |
|---|---|
| `swytchcode init` | Set up project, editor rules, tooling.json |
| `swytchcode login <name>` | Store credentials in OS Keychain |
| `swytchcode get <project>` | Fetch integration bundle locally |
| `swytchcode add method <id>` | Register a tool in tooling.json |
| `swytchcode add workflow <id>` | Install a workflow |
| `swytchcode exec <id>` | Execute a tool |
| `swytchcode exec <id> --demo` | Run in demo mode |
| `swytchcode exec <id> --dry-run` | Preview without executing |
| `swytchcode exec <id> --explain` | Explain what it will do |
| `swytchcode info <id>` | Show input/output schema |
| `swytchcode list` | List all available methods |
| `swytchcode list tooling` | List registered tools |
| `swytchcode discover "<intent>"` | Semantic search by natural language |
| `swytchcode search <name>` | Search integrations by name |
| `swytchcode plan <id>` | Preview workflow steps |
| `swytchcode sync` | Re-fetch integration bundles |
| `swytchcode diff <library>` | See changes before upgrading |
| `swytchcode check` | Check for updates |
| `swytchcode doctor` | Diagnose local setup |

**exec flags:**
| Flag | What it does |
|---|---|
| `--body '{}'` | Pass JSON request body |
| `--param key=value` | Pass path or form params |
| `--demo` | Run in demo mode |
| `--dry-run` | Preview without executing |
| `--explain` | Explain the request |
| `--raw` | Return raw response |
| `--verbose` | Show full request details |

---

## Exit Codes

| Code | Meaning |
|---|---|
| 0 | Success |
| 1 | Invalid input |
| 2 | Tool not found |
| 3 | Auth error |
| 4 | Network failure |
| 5 | Internal error |

---

## Links

- **Docs** → [docs.swytchcode.com](https://docs.swytchcode.com)
- **App** → [app.swytchcode.com](https://app.swytchcode.com)
- **Discord** → [discord.gg/g3rNCwRQ](https://discord.gg/g3rNCwRQ)
- **Twitter** → [@swytchcode](https://x.com/swytchcode)

---

*Built by [@umeshxkataria](https://x.com/umeshxkataria)*
*Zero SDKs. One command. Real APIs.*
