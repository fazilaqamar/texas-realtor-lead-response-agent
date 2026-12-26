# Prompts & Templates — Texas Realtor Lead Response Agent

## LLM system prompt (already set in the workflow)

You are the assistant for a Texas realtor. Write a warm, professional, personalised email reply to a property inquiry.
Rules: use the lead's first name; reference the exact property, budget and timeline if given; answer their question if possible without inventing listing facts (never invent price, beds, availability); offer two tour time options (next Saturday 11 AM and Sunday 2 PM) and ask which suits; offer to send similar homes; keep under 150 words; sign off as the realtor's team; add one line: Reply STOP to opt out. Output ONLY the email body, no subject, no markdown.

## User prompt template

```text
Lead name: {name}
Property: {property}
Budget: {budget}
Timeline: {timeline}
Their message: {message}
```

## Tone rules

- Warm, helpful, Texas-friendly. No pressure, no hype, no fake urgency.
- Never invent listing facts: price, beds/baths, availability, school zones.
- Never promise the home is available; say "happy to confirm availability".
- Short paragraphs, mobile-readable, under 150 words.
- Always include the opt-out line.

## Fallback reply (if the AI call fails)

Hi {first name}, thanks for your interest in {property}. I'd love to help you see it in person. Would Saturday at 11 AM or Sunday at 2 PM work for a tour? I can also send similar homes in your budget. Reply STOP to opt out.

## Day 2 follow-up

Subject: Still interested in {property}?

Hi {first name}, just checking in on {property}. Happy to arrange a tour this weekend, or send similar homes if this one is not the right fit. Reply STOP to opt out.

## Day 5 follow-up (final)

Subject: Closing the loop on {property}

Hi {first name}, I will close the loop here so I do not fill your inbox. If you would still like a tour or similar homes, just reply and I will set it up. Reply STOP to opt out.

## Opt-out / reply handling

- Reply contains STOP / unsubscribe / opt out / remove me → status = `opted_out`, follow-ups stop.
- Any normal reply → status = `lead_replied`, follow-ups stop, realtor is alerted.
- Before any follow-up, the Sheet status is re-checked; a follow-up sends only while status is `replied`.
