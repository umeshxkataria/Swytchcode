# Ship It

> One command. GitHub release created. Slack notified.

Built entirely on Swytchcode as the API execution layer. Zero SDKs. Zero direct API calls.

```bash
swytchcode exec repos.releas.create \
  --param owner=yourusername \
  --param repo=yourrepo \
  --body '{"tag_name":"v1.0.0","name":"Release","body":"shipped"}'

swytchcode exec chat.postmessage.chat.postmessage.create \
  --param channel=C0XXXXXXX \
  --param text="🚀 v1.0.0 shipped"
```

---

## What it does

Two commands:
1. Creates a GitHub release with your version tag and changelog
2. Sends a Slack message to your team channel

No SDKs. No boilerplate. No maintenance.

---

## Setup

```bash
# Install CLI
curl -fsSL https://cli.swytchcode.com/install.sh | sh

# Initialize
mkdir shipit && cd shipit
swytchcode init

# Fetch integrations
swytchcode get github
swytchcode get slack

# Register tools
swytchcode add method repos.releas.create
swytchcode add method chat.postmessage.chat.postmessage.create

# Login
swytchcode login github
swytchcode login slack

# Verify
swytchcode list tooling
```

---

## Run it

```bash
# Create GitHub release
swytchcode exec repos.releas.create \
  --param owner=yourusername \
  --param repo=yourrepo \
  --body '{"tag_name":"v1.0.0","name":"v1.0.0","body":"what shipped"}'

# Notify Slack
swytchcode exec chat.postmessage.chat.postmessage.create \
  --param channel=C0XXXXXXX \
  --param text="🚀 v1.0.0 shipped — github.com/yourusername/yourrepo/releases"
```

---

## Common Issues

See [PLAYBOOK.md](../PLAYBOOK.md#common-errors-and-fixes) for full error reference.

---

*Built in public by [@umeshxkataria](https://x.com/umeshxkataria)*
*Part of the [Swytchcode](https://github.com/umeshxkataria/Swytchcode) build-in-public series.*
