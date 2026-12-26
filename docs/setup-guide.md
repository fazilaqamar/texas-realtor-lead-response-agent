# Setup Guide — Texas Realtor Lead Response Agent

## Honest status

The workflow JSON is ready to import. Live execution needs your own n8n with Gmail, Google Sheets and Gemini credentials connected. Run the test cases before using it with real leads.

## 1. Create the Google Sheet

Create a Google Sheet with a tab named exactly **Leads**. First row headers (see `examples/Leads-sheet-template.csv`):

```text
received_at, name, email, phone, property, budget, timeline, message, dedupe_key, status, hot, followup_stage, last_contact_at
```

Copy the Sheet ID from the URL (the long ID after `/d/`).

## 2. Import the workflow into n8n

n8n → Workflows → Import from File → `workflow/texas-realtor-agent-workflow.json`.
The workflow imports inactive; finish the settings first.

## 3. Connect credentials (3 places)

Each node carries a placeholder credential; replace it with your own account:

- **Gmail** nodes → your Gmail OAuth account. This sends replies and runs the reply watcher.
- **Google Sheets** nodes → the Google account that owns the Sheet.
- **Gemini** node (8a) → an API key from Google AI Studio.

No credentials are included in this repository.

## 4. Replace placeholders

Search the workflow and replace:

- `REPLACE_GOOGLE_SHEET_ID` → your Sheet ID (in every Sheets node)
- `REPLACE_WITH_REALTOR_EMAIL` → the realtor's email for hot-lead and reply alerts (use your own email while testing)
- `REPLACE_WITH_OWNER_EMAIL` → the owner's email for error alerts

## 5. Connect the form webhook

Open node **1. Form Inquiry Webhook** and copy the Production URL.
Your website form POSTs JSON with these fields:

```text
name, email, phone, property, budget, timeline, message
```

Test without a form:

```bash
curl -X POST <Production URL> -H "Content-Type: application/json" \
  -d '{"name":"Sarah Mitchell","email":"your-test@email.com","phone":"713-555-0101","property":"3-bed in Katy, Houston","budget":"$420,000","timeline":"60 days","message":"Can we tour this weekend?"}'
```

## 6. Run the tests

Activate the workflow, then send the 10 cases in `examples/test-leads.csv` one by one. Each case lists its expected result. For Day 2/Day 5 follow-up tests, temporarily shorten the Wait nodes to 2–3 minutes, then set them back to days. For the reply-stop test, reply to the test email or send `STOP` — the Sheet status should become `lead_replied`/`opted_out` and no follow-up should send.

## 7. Go-live checklist

- [ ] 10/10 test cases pass
- [ ] Reply lands in inbox, not spam
- [ ] Sheet rows have correct fields (phone written as text)
- [ ] Duplicate lead gets no second reply
- [ ] STOP/reply stops follow-ups
- [ ] Hot-lead alert reaches the realtor
- [ ] Error alert reaches the owner (invalid email case)
- [ ] Wait nodes restored to 2 days / 3 days
- [ ] Real form connected to the webhook
