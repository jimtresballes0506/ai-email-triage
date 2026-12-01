# AI Email Triage & Draft Assistant

Automates inbox triage for executive and virtual assistants—cutting manual email sorting and drafting time while keeping a **human in the loop** before any reply is sent to a client.

---

## Architecture

```mermaid
flowchart LR
    A["1. Incoming Email\n(Make Custom Mailhook)"] --> B["2. Safe JSON Builder\n(JSON: Create JSON)"]
    B --> C["3. Gemini REST API\n(HTTP POST generateContent)"]
    C -. "503 / 429 Error\nAuto-Retry (3x)" .-> R["Break Error Handler\n(Incomplete Executions)"]
    C --> D["4. Parse AI Output\n(JSON: Parse JSON)"]
    D --> E["5. Log to Google Sheets\n(Status: Pending Review)"]
    E --> F{"6. Hybrid Filter\nPriority == Urgent\nOR Subject contains 'urgent'"}
    F -- "Matches" --> G["7. Instant Slack Alert\n(#urgent-alerts)"]
    F -- "Normal / Low" --> H["Logged Only\n(No Slack Noise)"]
```

---

## Key Technical & Reliability Highlights

- **Direct REST API Integration (No Black-Box Plugin):** Built in **Make.com** using a **Custom Mailhook** (webhook trigger) and a raw **HTTP `POST`** request to the Gemini `generateContent` REST endpoint (`gemini-3.8-flash` / `gemini-3.5-flash-lite`) with header-based authentication (`x-goog-api-key`).
- **Safe JSON Serialization & Structured Output:** Uses Make's `Create JSON` module to escape email line breaks and quotes before sending, enforces pure JSON responses via `generationConfig.responseMimeType: "application/json"`, and unpacks `priority`, `category`, `summary`, and `draft_reply` with `Parse JSON`.
- **Hybrid AI + Deterministic Routing:** Combines LLM priority classification (with explicit rules in the prompt) with a deterministic `OR` filter fallback (`priority == "Urgent"` **OR** `Subject` contains `"urgent"`, case-insensitive) so critical emails aren't missed if the model misclassifies.
- **Fault Tolerance & Error Handling:** Configured Make's **`Break` error handler** with **Incomplete Executions** enabled (automatic retries) to recover gracefully from transient `503` demand spikes or `429` rate limits without dropping client emails.
- **Human-in-the-Loop Safety & Data Governance:** Every email is logged to Google Sheets with `Status = Pending Review`—the system **never** auto-sends client replies. Accompanied by a plain-English SOP for nontechnical assistants covering usage, escalation, and PII/data-handling boundaries.

---

## How It Works

1. **Webhook Ingestion (`Webhooks -> Custom mailhook`):** Receives forwarded client emails immediately as structured fields (`From`, `Subject`, `Text`, `Date`).
2. **Payload Construction (`JSON -> Create JSON`):** Combines the triage prompt ([`prompts/triage-prompt.txt`](prompts/triage-prompt.txt)) with the email content and safely escapes special characters according to [`schemas/gemini-request-schema.json`](schemas/gemini-request-schema.json).
3. **LLM REST API Call (`HTTP -> Make a request`):** Sends an authenticated `POST` request to:
   ```text
   https://generativelanguage.googleapis.com/v1beta/models/gemini-3.8-flash:generateContent
   ```
   *(Lightweight fallback: `gemini-3.5-flash-lite`.)*
4. **Output Parsing (`JSON -> Parse JSON`):** Parses `candidates[1].content.parts[1].text` against [`schemas/email-triage-output-schema.json`](schemas/email-triage-output-schema.json).
5. **Centralized Triage Log (`Google Sheets -> Add a Row`):** Appends `Timestamp`, `Sender`, `Subject`, `Priority`, `Category`, `Summary`, `Draft Reply`, and `Status` (`Pending Review`) to `AI Email Triage Log`.
6. **Filtered Urgent Alerting (`Filter` -> `Slack -> Send a Message`):** Posts an instant summary alert to Slack only for urgent emails while keeping routine `Normal`/`Low` messages out of Slack.

---

## Security & Data-Handling Safeguards

- **Credential Protection:** API keys are passed in the `x-goog-api-key` HTTP header (never in URL query strings) and stored encrypted via Make's Credentials vault—never hardcoded or committed to source control.
- **Human-in-the-Loop Approval:** Drafted replies require assistant review and manual sending, preventing hallucinated commitments (e.g., invented meeting times) from reaching clients.
- **Data Minimization & Prohibited Data:** The operational SOP strictly prohibits forwarding passwords, 2FA codes, payment/banking details, government IDs, or NDA-restricted attachments into the triage flow.
- **Production Deployment Note:** This portfolio demo runs on free-tier APIs with synthetic test data; for live client data in production, an enterprise/paid API tier with zero-data-retention (no model training on prompts) is required.

---

## Troubleshooting & Lessons Learned

| Challenge Encountered | Root Cause | Resolution |
| :--- | :--- | :--- |
| `400 Bad Request` (`Unknown name "json"`) | Mapped the entire `Create JSON` `[bundle]` wrapper instead of the inner `JSON string` property. | Mapped `JSON string` directly so Gemini receives top-level `contents` and `generationConfig`. |
| `400 Bad Request` (invalid `responseMimeType`) | Malformed/empty MIME type in `generationConfig`. | Set exact lowercase `application/json` value and verified serialized output in `Create JSON`. |
| `503 Service Unavailable` | Temporary high-demand spike on default model. | Added `Break` error handler with auto-retries + documented `gemini-3.5-flash-lite` fallback. |
| Urgent email misclassified as `Low` | Missing/unmapped email body fields + vague priority definitions. | Fixed variable mapping, added explicit priority rules to the prompt, and added a deterministic `Subject contains "urgent"` OR fallback in the filter. |

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| [`docs/SOP-email-triage-assistant.md`](docs/SOP-email-triage-assistant.md) | 1-page nontechnical SOP written for executive/virtual assistants |
| [`prompts/triage-prompt.txt`](prompts/triage-prompt.txt) | Structured email triage & reply drafting prompt |
| [`schemas/gemini-request-schema.json`](schemas/gemini-request-schema.json) | Sample request JSON structure for Make's `Create JSON` module |
| [`schemas/email-triage-output-schema.json`](schemas/email-triage-output-schema.json) | Sample output JSON structure for Make's `Parse JSON` module |
| [`assets/README.md`](assets/README.md) | Guide for adding sanitized screenshots and demo video links |

---

## Demo & Screenshots

### 1. Make.com Scenario Overview (with Auto-Retry Error Handler & Urgent Filter)
![Make.com Scenario Overview](assets/scenario-overview.png)

### 2. Instant Slack Alert for Urgent Client Emails
![Slack Urgent Email Alert](assets/slack-urgent-alert.png)

### 3. Google Sheets Triage Log (`AI Email Triage Log`)
![Google Sheets Triage Log](assets/google-sheets-log.jpg)

- **Video Walkthrough (60–90s):** *(optional — add a Loom / screen recording link here)*
