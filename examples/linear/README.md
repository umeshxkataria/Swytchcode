# Linear Examples

Real commands. Real issues. Zero SDKs.

---

## Setup

```bash
swytchcode get linear
swytchcode login linear
```

For `swytchcode login linear` you need a **Linear API Key**.
Get it at: `linear.app/settings/api` → Create key → name it anything → copy.

---

## Create an Issue

Linear uses GraphQL. The `graphql.graphql.create` method accepts any GraphQL mutation.

```bash
swytchcode add method graphql.graphql.create

swytchcode exec graphql.graphql.create \
  --body '{
    "query": "mutation CreateIssue($title: String!, $teamId: String!) { issueCreate(input: { title: $title, teamId: $teamId }) { success issue { id title } } }",
    "variables": {
      "title": "New issue from Swytchcode",
      "teamId": "YOUR_TEAM_ID"
    }
  }'
```

**Get your Team ID:**
```bash
swytchcode exec graphql.graphql.create \
  --body '{
    "query": "{ teams { nodes { id name } } }"
  }'
```

---

## Get All Issues

```bash
swytchcode exec graphql.graphql.create \
  --body '{
    "query": "{ issues(first: 10) { nodes { id title state { name } } } }"
  }'
```

---

## Update Issue Status

```bash
swytchcode exec graphql.graphql.create \
  --body '{
    "query": "mutation UpdateIssue($id: String!, $stateId: String!) { issueUpdate(id: $id, input: { stateId: $stateId }) { success } }",
    "variables": {
      "id": "ISSUE_ID",
      "stateId": "STATE_ID"
    }
  }'
```

---

## Common Errors

**`401 Unauthorized`**
→ Run `swytchcode login linear` with your API key from `linear.app/settings/api`.

**`teamId required`**
→ Run the Get Teams query first to find your team ID.
