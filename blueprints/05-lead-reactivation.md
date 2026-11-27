# 5. Lead reactivation

**Goal:** re-engage old leads who never booked or never bought.

## Build the audience (Smart List)
- Created more than 60-90 days ago
- No appointment booked, no active opportunity
- Has a valid phone and **has not opted out**

## Campaign (3 touches over about a week)
1. **Day 0, SMS:** "Hi {{contact.first_name}}, it's {{user.first_name}} from {{custom_values.business_name}}. You asked about <service> a while back. Still looking? If so I can get you a quote this week. Reply STOP to opt out."
2. **Day 3, Email:** a short helpful email with a clear call to action and booking link
3. **Day 7, SMS:** "Last note from me. If timing's better later, just reply 'later' and I'll check back in a month."

## Handling replies
- Any reply → remove from campaign, add tag `reactivated`, notify the team
- `later` → tag `nurture-30d`, wait 30 days, send one more check
- `STOP` → do not contact again

## Tips
- Send in small batches first and watch delivery and opt-out rates.
- Respect local quiet hours and send during business hours.
- Only contact people you have a lawful basis to contact.
