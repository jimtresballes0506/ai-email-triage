# ai-email-triage
Automates inbox triage for executive assistants—cuts manual sorting/drafting time while keeping a human in the loop before any email is sent.

-Built in Make.com using Webhooks (Custom Mailhook) and a direct REST API POST call to the Gemini API (no black-box plugin).
-Enforced structured JSON output (responseMimeType: application/json) + Create JSON / Parse JSON serialization.
-Combined AI classification with a deterministic filter fallback (priority == Urgent OR Subject contains "urgent").
-Added Break error handler + incomplete execution retries to handle transient 503/429 API outages without dropping emails.
-Applied human-in-the-loop safety (Pending Review status) + documented PII/security boundaries (and noted using paid/zero-data-retention API tiers for real client production data).
