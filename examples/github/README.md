# GitHub Examples

Real commands. Real outputs. Zero SDKs.

---

## Setup

```bash
swytchcode get github
swytchcode login github
```

For `swytchcode login github` you need a **classic Personal Access Token** with `repo` scope.
Get one at: `github.com/settings/tokens` → Tokens (classic)

---

## Create a Release

```bash
swytchcode add method repos.releas.create

swytchcode exec repos.releas.create \
  --param owner=yourusername \
  --param repo=yourrepo \
  --body '{"tag_name":"v1.0.0","name":"Release v1.0.0","body":"what changed"}'
```

Expected: `status_code: 201` + `html_url` of the new release.

---

## Create an Issue

```bash
swytchcode add method repos.issue.create

swytchcode exec repos.issue.create \
  --param owner=yourusername \
  --param repo=yourrepo \
  --body '{"title":"Bug: something broke","body":"steps to reproduce"}'
```

---

## Create a Repository

```bash
swytchcode add method user.repo.create

swytchcode exec user.repo.create \
  --body '{"name":"my-new-repo","description":"built with swytchcode","private":false}'
```

---

## Get Repo Info

```bash
swytchcode add method repos.repo.get

swytchcode exec repos.repo.get \
  --param owner=yourusername \
  --param repo=yourrepo
```

---

## Common Errors

**403 Resource not accessible**
→ Your token needs `repo` scope. Regenerate at `github.com/settings/tokens` → Tokens (classic) → check `repo` top-level checkbox.

**404 Not Found**
→ Check `owner` and `repo` spelling — case sensitive.

**401 Requires authentication**
→ Run `swytchcode login github` and paste your token.
