# SOP: Using the AI Email Triage & Draft Assistant

**Audience:** Executive Assistants & Operations Staff (Nontechnical)  
**Owner:** AI Automation Specialist  
**Workflow Platform:** Make.com + Google Sheets + Slack

---

## 1. Purpose

This automation reviews incoming client emails, summarizes what the sender needs, assigns a priority level (`Urgent`, `Normal`, or `Low`), drafts a polite reply, and posts an instant Slack alert for urgent messages. It saves manual inbox-sorting time while keeping an assistant in full control before any reply is sent.

---

## 2. Daily Workflow (Step-by-Step)

1. **Forward client emails** that need triage to the dedicated intake email address:  
   `[Insert Team Intake Mailhook Address Here]`
2. **Monitor `#urgent-alerts` in Slack** for immediate notifications on high-priority emails.
3. **Open the `AI Email Triage Log` Google Sheet** and review all rows with Status = **`Pending Review`**:
   - Read the **Summary**, **Priority**, and **Category**.
   - Review the **Draft Reply** carefully—verify all dates, times, names, and client preferences.
   - Copy and edit the reply in your email client, then **send it manually**. *(This automation never sends emails to clients automatically.)*
4. **Update the `Status` column** from `Pending Review` to **`Sent`** (or **`No Action Needed`**).

---

## 3. How Priority Levels Are Assigned

- **Urgent:** Subject or message mentions urgent/ASAP/emergency, flight or travel delays, meeting changes within 48 hours, VIP/investor/client escalations, or deadlines within 24 hours. *(Triggers an immediate Slack alert.)*
- **Normal:** Standard client requests, scheduling more than 2 days away, or routine follow-ups. *(Logged in Google Sheets only.)*
- **Low:** Newsletters, FYIs, optional/no-rush messages, or automated notifications. *(Logged in Google Sheets only.)*

---

## 4. Data Security Rules (Do NOT Forward)

To protect client privacy, **never** forward emails that contain:

- Passwords, login links, 2FA/OTP codes, or account recovery details
- Credit card numbers, bank account numbers, or financial credentials
- Government IDs, SSNs, passport numbers, or personal medical records
- Confidential legal contracts or NDA-restricted attachments

Handle those messages manually inside approved, secure client systems.

---

## 5. Troubleshooting & When to Escalate

| What You See | What To Do |
| :--- | :--- |
| An email does not appear in `AI Email Triage Log` within 5 minutes | Confirm you forwarded it to the exact intake address. If the AI service has a brief outage, the system automatically retries up to 3 times. If it is still missing after 10 minutes, handle the email manually and notify the Automation Specialist. |
| An urgent email was marked `Normal` or `Low` | Handle the email immediately based on your own judgment, update the **Priority** column in Google Sheets, and share the example with the Automation Specialist so the triage rules can be refined. |
| A draft reply sounds off-tone or assumes a meeting time | Never send a draft without editing it. Adjust the wording before sending and flag recurring issues to the Automation Specialist. |
| Duplicate or repeated Slack alerts | Mute the channel temporarily if needed and notify the Automation Specialist to check the Make scenario execution log. |
