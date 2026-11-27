# Voice AI Receptionist Kit

Templates for building an **AI voice receptionist** that answers calls for a local service business, collects the right details, and books appointments. Works with any voice-agent platform (including GoHighLevel's Voice AI) since it's just prompt structure and process.

## What's inside

| File | Purpose |
|---|---|
| [`prompts/receptionist-system-prompt.md`](prompts/receptionist-system-prompt.md) | A fill-in-the-blanks system prompt for an appointment-booking receptionist |
| [`prompts/knowledge-base-template.md`](prompts/knowledge-base-template.md) | How to structure the business knowledge the agent answers from |
| [`checklists/qa-checklist.md`](checklists/qa-checklist.md) | Test calls to run before going live |

## Design principles

1. **One goal per call:** get the caller booked (or hand off to a human).
2. **Short turns.** Voice is not chat. One or two sentences, one question at a time.
3. **Never invent.** If the answer isn't in the knowledge base, say so and offer a callback.
4. **Always have an escape hatch.** Emergencies and frustrated callers go to a human.
5. **Get client approval of the script** before launch, and test with real calls.

## Suggested build process

1. Interview the owner: services, service area, hours, pricing rules, emergencies, what they never want promised
2. Fill in the knowledge base template
3. Fill in the system prompt
4. Connect booking (calendar) and notifications (SMS/email to the owner after each booking)
5. Run the QA checklist, fix, retest
6. Launch, then review call recordings weekly for the first month

## About

Maintained by [Muqeet](https://github.com/akinloluabdulmuqeet2001-blip). I build AI voice and chat automation for service businesses. [Book a call](https://calendly.com/akinloluabdulmuqeet-consultant).

License: MIT
