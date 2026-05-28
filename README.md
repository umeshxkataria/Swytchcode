# Swytchcode

> The API execution layer for developers and AI agents.

Instead of installing SDKs and writing boilerplate   you exec integrations.

```bash
npx swytchcode exec stripe.create_payment --demo
```

Real API. Real response. Zero setup.

---

## The Problem

Every developer has written this:

```javascript
const { Octokit } = require('@octokit/rest')
const { WebClient } = require('@slack/web-api')
const Stripe = require('stripe')

const octokit = new Octokit({ auth: process.env.GITHUB_TOKEN })
const slack = new WebClient(process.env.SLACK_TOKEN)
const stripe = Stripe(process.env.STRIPE_SECRET_KEY)

// 40 more lines before any business logic
```

3 SDKs. 5 env vars. 50 lines. Breaks when APIs update.

**The Swytchcode way:**

```bash
swytchcode exec github.create_release --body '{"tag_name":"v1.0.0"}'
swytchcode exec slack.post_message --body '{"channel":"#releases","text":"shipped"}'
swytchcode exec stripe.create_payment --body '{"amount":5000,"currency":"usd"}'
```

0 SDKs. 0 boilerplate. 3 lines.

---

## What's in This Repo

| File/Folder | What it is |
|---|---|
| [PLAYBOOK.md](./PLAYBOOK.md) | Complete CLI guide   setup to production |
| [examples/github](./examples/github) | GitHub integration examples |
| [examples/slack](./examples/slack) | Slack integration examples |
| [examples/stripe](./examples/stripe) | Stripe integration examples |
| [examples/linear](./examples/linear) | Linear integration examples |
| [shipit/](./shipit) | Ship It   open source release automation built on Swytchcode |

---

## Quick Start

**No install. Try it now:**

```bash
npx swytchcode exec stripe.create_payment --demo
```

**Full setup:**

```bash
# Install
curl -fsSL https://cli.swytchcode.com/install.sh | sh

# Initialize
mkdir myproject && cd myproject
swytchcode init

# Find an integration
swytchcode discover "send a slack message"

# Fetch and register
swytchcode get slack
swytchcode add method chat.postmessage.chat.postmessage.create

# Execute
swytchcode exec chat.postmessage.chat.postmessage.create \
  --param channel=C0XXXXXXX \
  --param text="hello from one line"
```

---

## Resources

- **Docs** → [docs.swytchcode.com](https://docs.swytchcode.com)
- **App** → [app.swytchcode.com](https://app.swytchcode.com)
- **Discord** → [discord.gg/g3rNCwRQ](https://discord.gg/g3rNCwRQ)
- **Twitter** → [@swytchcode](https://x.com/swytchcode)

---

## Built in Public

This repo is maintained by [@umeshxkataria](https://x.com/umeshxkataria)   DevRel at Swytchcode.

Follow the build journey on Twitter for daily updates, terminal recordings, and everything that breaks along the way.

---

*Zero SDKs. One command. Real APIs.*
