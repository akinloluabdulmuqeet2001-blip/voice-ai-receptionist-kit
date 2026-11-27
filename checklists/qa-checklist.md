# QA checklist before going live

Run each as a real phone call and note the result.

## Happy path
- [ ] Caller books a standard appointment end to end
- [ ] Name, phone, address, and issue are captured correctly
- [ ] Date/time is repeated back correctly
- [ ] Booking appears in the calendar
- [ ] Confirmation text/email goes to the caller
- [ ] Owner notification/summary arrives with correct details

## Edge cases
- [ ] Caller asks a price that is in the knowledge base
- [ ] Caller asks a price that is NOT in the knowledge base (agent doesn't invent)
- [ ] Caller asks about a service the business doesn't offer
- [ ] Caller is outside the service area
- [ ] Caller wants a time that isn't available
- [ ] Caller changes their mind mid-call
- [ ] Caller speaks fast, mumbles, or has background noise
- [ ] Caller interrupts the agent
- [ ] Caller asks "Are you a robot?" (answer honestly)

## Safety and escalation
- [ ] Emergency keyword triggers the emergency flow
- [ ] Angry caller is transferred or gets a callback promise
- [ ] Caller asks for a human

## Final checks
- [ ] Owner has approved the script and knowledge base in writing
- [ ] After-hours behavior tested
- [ ] Recording/disclosure requirements checked for the business's region
- [ ] Plan to review call recordings weekly for the first month
