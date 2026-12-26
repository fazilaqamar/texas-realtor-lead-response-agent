# Texas Realtor Lead Response Agent

An n8n workflow that replies to new property inquiries in minutes, logs every lead, and follows up automatically — so a realtor does not lose a buyer because the inquiry arrived at 11pm.

Built by [Fazila Qamar](https://github.com/fazilaqamar) as a personal project, building on n8n automation experience from an AI & Automation internship at Id Logix. It is not Id Logix work and has no clients yet.

## The problem

Realtors rarely lose leads because of bad sales skills. They lose them because a buyer inquires in the evening, nobody replies until morning, and by then the buyer has booked a tour with someone else. Manual follow-up makes it worse: Day 2 and Day 5 check-ins are the first thing dropped on a busy day.

## What it does

1. **Intake** — a webhook receives the inquiry (name, email, phone, property, budget, timeline, message) from a website form.
2. **Validation** — invalid emails or missing required fields trigger an owner alert instead of a broken reply.
3. **Dedupe** — the lead is checked against Google Sheets by `email + property`; a duplicate never gets a second reply.
4. **Personalised reply** — Gemini drafts a warm reply using the lead's name, property, budget and timeline, offering two tour times. The prompt forbids inventing listing facts (price, beds, availability). A fallback template is used if the model fails.
5. **Logging** — the lead is appended to Google Sheets with status, hot flag and follow-up stage.
6. **Hot-lead alert** — pre-approved buyers, urgent timelines or tour requests alert the realtor immediately.
7. **Follow-ups** — Day 2 and Day 5 follow-ups send only if the sheet status is still `replied`.
8. **Reply / opt-out watcher** — any reply stops follow-ups and alerts the realtor; `STOP` marks the lead `opted_out`.
9. **Error alerts** — Gmail/Sheets failures alert the owner instead of failing silently.

## Architecture

```text
Website form
    │  POST (JSON)
    ▼
n8n Webhook ──► Validate ──► Dedupe (Google Sheets lookup)
                                  │ not a duplicate
                                  ▼
                          Gemini reply draft ──► Gmail send
                                  │
                                  ▼
                          Google Sheets log ──► Hot? ──► Realtor alert
                                  │
                    ┌─────────────┴─────────────┐
                    ▼                           ▼
             Day 2 / Day 5 follow-ups    Reply watcher
             (status checked first)      (reply/STOP stops follow-ups)
```

28 nodes: webhook, validation, dedupe, Gemini chain, Gmail send, Sheets append, hot-lead alert, two follow-up branches with status re-checks, reply/opt-out watcher, and error handling.

## Honest test status

- **26 Dec 2026 — first live test passed end to end** in a local n8n instance using pinned sample data: validation, dedupe (no match), Gemini reply generation, Gmail reply sent, Google Sheets row appended (`status=replied`, `hot=TRUE`), hot-lead alert sent.
- **Not yet tested:** the real webhook POST path, duplicate-lead handling, Day 2/Day 5 timing, reply/opt-out stopping, and error paths. Test cases for all of these are in [`examples/test-leads.csv`](examples/test-leads.csv).
- Known issue from test 1: a phone number beginning with `+` was interpreted as a formula by Sheets; write phone as text in the append mapping.

Nothing here is presented as client work or production-proven. The checklist lives in [`docs/testing-checklist.md`](docs/testing-checklist.md).

## Setup

Full steps in [`docs/setup-guide.md`](docs/setup-guide.md). In short:

1. Create a Google Sheet with a tab named `Leads` using [`examples/Leads-sheet-template.csv`](examples/Leads-sheet-template.csv).
2. Import [`workflow/texas-realtor-agent-workflow.json`](workflow/texas-realtor-agent-workflow.json) into n8n.
3. Connect your own Gmail, Google Sheets and Gemini credentials (placeholders are in the file; no credentials are included).
4. Replace `REPLACE_GOOGLE_SHEET_ID`, `REPLACE_WITH_REALTOR_EMAIL` and `REPLACE_WITH_OWNER_EMAIL`.
5. Point your form at the webhook Production URL and run the 10 test cases.

## Demo

A 58-second walkthrough video with sample data exists locally and will be linked here once published. Screenshots of a real n8n execution will be added after the remaining tests pass — no simulated screenshots are presented as real.

## Repository layout

```text
├── README.md
├── workflow/
│   └── texas-realtor-agent-workflow.json   # importable n8n workflow (sanitised)
├── docs/
│   ├── setup-guide.md
│   ├── prompts.md
│   └── testing-checklist.md
└── examples/
    ├── test-leads.csv                      # 10 test cases with expected results
    └── Leads-sheet-template.csv            # Google Sheets headers
```

## Tech

n8n · Google Gemini · Gmail API · Google Sheets API · webhooks · REST APIs

## Author

Fazila Qamar — AI Engineer, Lahore, Pakistan.
[GitHub](https://github.com/fazilaqamar) · [LinkedIn](https://www.linkedin.com/in/fazila-qamar) · [Portfolio](https://fazila-qamar-portfolio.netlify.app/)
