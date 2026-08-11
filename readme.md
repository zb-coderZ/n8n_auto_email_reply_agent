# AI-Powered Gmail Auto-Reply System (n8n)

An n8n workflow that reads incoming Gmail emails, classifies them by intent (Order / Payment / Inquiry), and drafts a context-aware AI reply for human review — built for e-commerce customer support.

## 🧠 How It Works

```
Gmail Trigger → Text Classifier (Gemini) → 3 branches:
                                             ├── Order    → AI Agent → Create Draft
                                             ├── Payment  → AI Agent → Create Draft
                                             └── Inquiry  → AI Agent → Create Draft
```

1. **Gmail Trigger** polls the inbox for new emails.
2. **Text Classifier** (Google Gemini) reads the subject + body and sorts the email into one of three categories based on intent.
3. Each category routes to its own **AI Agent node**, using a category-specific system prompt with strict rules (no fake data, no promises, consistent tone).
4. The AI-generated reply is placed into Gmail as a **draft**, threaded correctly under the original conversation — never auto-sent.
5. A human reviews and manually sends the draft.

## 📂 Categories & Logic

| Category | Trigger Condition | Reply Behavior |
|---|---|---|
| **Order** | Status, tracking, delivery, cancellation, new order | Never invents order/tracking numbers or dates; asks for order ID if missing |
| **Payment** | Refunds, double charges, billing disputes, failed transactions | Never confirms refund amount/timeline; leads with empathy if customer is upset |
| **Inquiry** | Pre-purchase questions — pricing, sizing, availability | Warmer, sales-oriented tone; never quotes exact price/stock unless known |

Category descriptions are written to be **mutually exclusive** — e.g. Payment explicitly overrides Order if both terms appear in one email, since ambiguous/overlapping descriptions caused misclassification during testing.

## ⚙️ Tech Stack

- **n8n** — self-hosted via Docker
- **Gmail API** (OAuth2) — trigger + draft creation
- **Google Gemini API** — classification + reply generation
- **Docker Compose** — local deployment

## 🐳 Setup

### 1. Run n8n via Docker

```bash
docker compose up -d
```

Access the editor at `http://localhost:5678`.

### 2. Gmail OAuth2 credential

1. Create a Google Cloud project
2. Enable the **Gmail API**
3. Configure OAuth consent screen (External, add yourself as a test user)
4. Create an OAuth Client ID (Web application) with redirect URI:
   ```
   http://localhost:5678/rest/oauth2-credential/callback
   ```
5. Paste Client ID/Secret into n8n's Gmail OAuth2 credential and authorize

### 3. Gemini API credential

1. Get an API key from [Google AI Studio](https://aistudio.google.com)
2. Add it as a Google Gemini(PaLM) API credential in n8n
3. Recommended model: `gemini-2.5-flash` (default in this workflow) or `gemini-3.5-flash-lite` — avoid `-preview` models, they have a much lower free-tier daily quota

### 4. Import the workflow

- In n8n: **Workflows → Import from File** → select `workflow.json`
- Connect your Gmail and Gemini credentials to the relevant nodes
- Activate the workflow

> `workflow.json` in this repo has all credential IDs, webhook IDs, and instance ID stripped out (`YOUR_..._ID` placeholders). This is intentional — n8n workflow exports embed real credential/instance references that shouldn't be public. After importing, just reconnect your own Gmail and Gemini credentials on each node.

## 🔑 Key Design Decisions

- **Draft mode, not auto-send** — every reply is human-reviewed before going out. This is a deliberate safety choice for a system handling payment/refund language.
- **Thread ID is always set** on the Create Draft node so replies stay correctly nested in the original Gmail conversation instead of appearing as disconnected new emails.
- **System vs. User message separation** in each AI Agent node — the system prompt holds fixed rules/tone, the user message pulls the live email content via expression, so prompts don't need to be rewritten per email.

## 🚧 Known Limitations / Next Steps

- Currently practice/demo scale — not yet tested at production email volume
- No fallback category for edge cases that don't cleanly classify (e.g. spam, unrelated emails)
- No retry/error handling for Gemini API rate limits (free tier caps at 20–1500 requests/day depending on model)
- Not yet deployed for a real client inbox — built as a learning project to understand n8n's trigger → AI → action pattern before productizing

## 📸 Demo

_(Add screenshot/GIF of the workflow canvas + a sample classified draft here)_

## 🧑‍💻 Author

Built by **Zohaib Zulfiqar** — [Haythix AI](#), AI automation & DevOps.