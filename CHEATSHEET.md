# n8n for Developers — 1-Page Cheatsheet

## Core concepts in 60 seconds

| Concept | What it is | Analogy |
|---|---|---|
| **Workflow** | A directed graph of nodes | A function with named steps |
| **Node** | Single unit of work (fetch, transform, send) | A function call |
| **Trigger node** | The first node — starts execution | `event.listen(...)` |
| **Credentials** | Encrypted store for API keys / passwords | `.env` but UI-managed |
| **Expressions** | `={{ ... }}` — reference data from other nodes | Template literals |
| **Execution** | One run of a workflow (success / error / waiting) | One request/response cycle |
| **Item** | Single data record flowing through a node | One row / one object |
| **Connection** | Arrow between nodes; passes item array | Return value piped to next fn |

---

## Trigger types

| Type | When to use | Example nodes |
|---|---|---|
| **Webhook** | External service pushes events | Webhook, HTTP In |
| **Schedule / Cron** | Time-based polling or periodic jobs | Schedule Trigger, Cron |
| **Polling** | n8n checks a source on an interval | IMAP, RSS, DB polling |
| **Manual** | Dev/test — click "Execute workflow" | Manual Trigger |
| **App event** | Native integration event | GitHub, Slack, Airtable triggers |

---

## Expression syntax

```
{{ $json.fieldName }}                  // current node's output field
{{ $('Node Name').item.json.field }}   // field from a specific upstream node
{{ $now.toISO() }}                     // current timestamp (Luxon)
{{ $items().length }}                  // count of items in current input
{{ JSON.stringify($json.array) }}      // serialize for HTTP body
{{ $json.text.slice(0, 4000) }}        // truncate string
```

Expressions run in a sandboxed JS context. Full Luxon (dates) and lodash-like helpers available.

---

## HTTP Request node — quick patterns

**POST JSON body:**
Set "Body Content Type" to `JSON`, use "Specify Body" → `Using JSON`, paste your template with `={{ ... }}` expressions.

**Auth options:**
- Header Auth: add `Authorization: Bearer {{ $credentials.token }}`
- Query Auth: append `?api_key=...` in URL
- Credentials manager: use built-in OAuth2 / API Key credential types

**Read response:**
Next node sees `$json.fieldName` for the parsed JSON body.

---

## Code node (when you need real logic)

```javascript
// Process all input items
const results = [];
for (const item of $input.all()) {
  const { data } = item.json;
  results.push({
    json: {
      processed: data.toUpperCase(),
      timestamp: new Date().toISOString()
    }
  });
}
return results;

// Single item shorthand
return [{ json: { result: $input.item.json.value * 2 } }];
```

---

## n8n vs writing code — when to choose what

### Use n8n when:
- Connecting 2+ SaaS tools without custom logic
- Non-engineers need to edit or monitor the flow
- Rapid prototyping (minutes vs hours)
- Built-in retry, error routing, and execution logs are valuable
- Scheduling or polling is the trigger mechanism
- You need a visual audit trail of executions

### Write code (Python/Node) instead when:
- Logic is deeply conditional or recursive
- Performance matters (n8n adds ~50-200ms overhead per node)
- You need complex data structures, loops over large arrays (1000+ items)
- The workflow would need 30+ nodes — at that point code is more readable
- You need real unit tests
- Output must be deterministic and easily version-controlled without a UI

### The hybrid sweet spot:
Use n8n as the **orchestrator** (triggers, routing, API calls) and **Code nodes** or external microservices for the heavy logic. n8n calls your endpoint; your code does the work.

---

## Common gotchas

1. **`N8N_ENCRYPTION_KEY` is permanent.** Set it before creating any credentials. Changing it later breaks all stored credentials.

2. **Webhook URLs change between test and production.** Test URL: `/webhook-test/<path>`. Production URL: `/webhook/<path>`. Activate the workflow to get the production URL.

3. **Items are arrays.** Every node receives and returns an array of items. If an upstream node returns 5 emails, your next node runs once with 5 items (unless you add a Split In Batches node).

4. **`$json` vs `$input.item.json`.** Inside a Code node use `$input.item.json`. In expressions elsewhere use `$json`.

5. **Credentials are per-environment.** Exported workflow JSON does NOT include credential values — only placeholder IDs. Credentials must be re-created after import.

6. **Error handling.** Add an "Error Trigger" workflow (Settings → Error Workflow) to catch and alert on any workflow failure. Without it, errors are silent in production.

---

## Useful keyboard shortcuts (workflow editor)

| Action | Shortcut |
|---|---|
| Add node | Tab or double-click canvas |
| Execute workflow (test) | Ctrl/Cmd + Enter |
| Save | Ctrl/Cmd + S |
| Select all | Ctrl/Cmd + A |
| Zoom to fit | Ctrl/Cmd + Shift + H |
| Copy node | Ctrl/Cmd + C |
| Paste node | Ctrl/Cmd + V |

---

## Quick reference: node types used in this package

| Node | Type string | Purpose |
|---|---|---|
| Webhook | `n8n-nodes-base.webhook` | Receive HTTP POST/GET |
| HTTP Request | `n8n-nodes-base.httpRequest` | Call any REST API |
| Set | `n8n-nodes-base.set` | Assign / rename fields |
| Code | `n8n-nodes-base.code` | Custom JS logic |
| If | `n8n-nodes-base.if` | Branch on condition |
| IMAP Email | `n8n-nodes-base.emailReadImap` | Poll mailbox |
| Slack | `n8n-nodes-base.slack` | Post message to channel |
| Respond to Webhook | `n8n-nodes-base.respondToWebhook` | Send HTTP response back |
