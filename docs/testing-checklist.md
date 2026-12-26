# Testing Checklist — Texas Realtor Lead Response Agent

Honest status (26 Dec 2026): a complete importable n8n workflow (28 nodes: webhook, validation, dedupe, Gemini reply, Gmail send, Sheets append, hot-lead alert, Day 2/Day 5 follow-ups with status check, reply/opt-out watcher, error alerts) with setup guide, prompts and 10 test cases.

## Live test 1 — 26 Dec 2026, PASS (partial path)

Nodes 1–13 executed in a local n8n instance on pinned sample data: validation passed, dedupe found no match, Gemini generated the reply, Gmail sent it, a Google Sheets row was appended (`status=replied`, `hot=TRUE`), and the hot-lead alert was sent.

Not exercised in test 1: the real webhook POST path (pinned mock data was used), Wait/follow-up branches, opt-out, duplicate handling.

Known issue: a phone number starting with `+` was read as a formula by Sheets (`#ERROR!`). Fix: write phone as text in the append mapping.

## Remaining live tests

- [ ] Live form submission triggers the workflow via webhook POST
- [ ] Gemini reply quality and tone across varied inquiries
- [ ] Gmail delivery lands in inbox, not spam
- [ ] Google Sheets entry has correct fields, phone as text
- [ ] Day 2 / Day 5 follow-ups fire on time (test with shortened Waits)
- [ ] Follow-ups stop automatically on reply or opt-out
- [ ] Duplicate lead gets no second reply
- [ ] Error handling: API failure, invalid email, empty fields → owner alert
- [ ] Hot-lead alert reaches the realtor

Test data: `examples/test-leads.csv` (10 cases with expected results).
