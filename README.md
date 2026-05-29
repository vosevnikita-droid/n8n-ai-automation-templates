# WP9 — Self-Hosted n8n + AI Automation Flows

Portfolio package demonstrating self-hosted n8n with three production-ready AI workflow templates.

---

## What's included

| File | Purpose |
|---|---|
| `docker-compose.yml` | One-command n8n deployment |
| `.env.example` | Environment variable template — copy to `.env` before first start |
| `workflows/email-to-ai-summary.json` | Email → Claude → Slack digest |
| `workflows/claude-chatbot.json` | Webhook-based Claude chatbot |
| `workflows/rag-search.json` | RAG pipeline: embeddings + Pinecone + Claude |
| `.gitignore` | Keeps secrets out of version control |

---

## Quick start

### 1. Prerequisites

- Docker + Docker Compose installed
- Ports 5678 free on the host

### 2. Configure secrets

Copy the example env file and fill in your values:

```bash
cp .env.example .env
# Edit .env — never commit this file
```

Minimum required variables:

```env
N8N_BASIC_AUTH_USER=admin
N8N_BASIC_AUTH_PASSWORD=your-strong-password-here
N8N_ENCRYPTION_KEY=generate-with-openssl-rand-hex-32
N8N_HOST=localhost          # or your public domain
WEBHOOK_URL=http://localhost:5678/
TIMEZONE=Europe/Berlin
```

Generate a safe encryption key:

```bash
openssl rand -hex 32
```

### 3. Start n8n

```bash
docker compose up -d
```

n8n is now running at **http://localhost:5678**.

Log in with the credentials set above.

### 4. Verify it's up

```bash
curl -u admin:your-password http://localhost:5678/healthz
# Expected: {"status":"ok"}
```

### 5. Stop / restart

```bash
docker compose down          # stop, keep data
docker compose down -v       # stop + wipe volume (destructive)
docker compose restart n8n   # rolling restart
```

---

## How to import each workflow

All three workflows are standard n8n JSON exports. Steps are identical for each:

**Step 1.** Open n8n in your browser at http://localhost:5678 and log in.

**Step 2.** In the left sidebar, click **Workflows**, then click the **+** button (top-right) to create a new workflow, or click the import icon (looks like a cloud with an arrow) if you want to use the import option directly from the Workflows list.

**Step 3.** Inside the workflow editor, open the menu (three-dot icon, top-right) and select **Import from file**.

**Step 4.** Browse to the `workflows/` folder and select the JSON file you want to import (e.g., `email-to-ai-summary.json`). Click **Open**.

**Step 5.** The workflow canvas will populate with all nodes already connected. Review the layout — nodes are pre-positioned for readability.

**Step 6.** Before activating, set up credentials for each node that requires them (see the Credentials section below). Click a node, then click the credential dropdown — it will prompt you to add a new credential if none exist.

**Step 7.** Click **Save** (floppy disk icon, top-right), then toggle the workflow to **Active** using the switch in the top-right corner.

---

## Credentials to configure

After importing, each workflow needs credentials wired up in n8n's **Credentials** manager (Settings → Credentials):

### email-to-ai-summary

| Node | Credential type | What to fill in |
|---|---|---|
| IMAP Email Trigger | IMAP | Host, port, user, password for your mailbox |
| Claude AI Summary | HTTP Header Auth | Header: `x-api-key`, Value: your Anthropic API key |
| Send to Slack | Slack API | Slack Bot Token (from api.slack.com/apps) |

### claude-chatbot

| Node | Credential type | What to fill in |
|---|---|---|
| Call Claude API | HTTP Header Auth | Header: `x-api-key`, Value: your Anthropic API key |

### rag-search

| Node | Credential type | What to fill in |
|---|---|---|
| Generate Embedding | HTTP Header Auth | Header: `Authorization`, Value: `Bearer sk-...` (OpenAI key) |
| Pinecone Vector Search | HTTP Header Auth | Header: `Api-Key`, Value: your Pinecone API key |
| Claude RAG Answer | HTTP Header Auth | Header: `x-api-key`, Value: your Anthropic API key |

> **Pinecone index host:** In the `Pinecone Vector Search` node, replace `YOUR-INDEX-HOST.svc.aped-4627-b74a.pinecone.io` with the actual host for your index. Retrieve it via the Pinecone console or `GET https://api.pinecone.io/indexes/{index_name}` — the `host` field in the response is the full hostname to use (e.g. `my-docs-abc123.svc.us-east1-aws.pinecone.io`).

> Tip: n8n credential objects are encrypted at rest using your `N8N_ENCRYPTION_KEY`. Never store raw keys in node parameters — always use the Credentials manager.

---

## Testing the webhook-based flows

After activating a workflow, get its test webhook URL from the Webhook node. Example calls:

### Claude Chatbot

```bash
curl -X POST http://localhost:5678/webhook/claude-chat \
  -H "Content-Type: application/json" \
  -d '{"message": "What is the capital of France?", "system_prompt": "Be brief."}'
```

Expected response:
```json
{
  "success": true,
  "reply": "Paris.",
  "usage": {"input_tokens": 25, "output_tokens": 4},
  "model": "claude-3-5-sonnet-20241022"
}
```

### RAG Search

```bash
curl -X POST http://localhost:5678/webhook/rag-search \
  -H "Content-Type: application/json" \
  -d '{"question": "What is our refund policy?", "top_k": 3, "namespace": "docs"}'
```

---

## Production checklist

- [ ] Change default admin password
- [ ] Set a strong random `N8N_ENCRYPTION_KEY` (cannot be changed after first run)
- [ ] Put n8n behind a reverse proxy (Nginx / Caddy) with HTTPS
- [ ] Set `N8N_HOST` and `WEBHOOK_URL` to your public domain
- [ ] Enable n8n's built-in error workflow (Settings → Workflows → Error Workflow)
- [ ] Set up automated volume backups (`n8n_data` Docker volume)
