# 2. Missed-call text-back

**Goal:** when a call isn't answered, text the caller right away so the lead doesn't call the next business.

## Setup options
- Use GoHighLevel's built-in missed-call text-back setting on the phone number, **or**
- Build a workflow triggered by a missed/unanswered call status, if you need more control

## Actions (workflow version)
1. **Trigger:** inbound call with no answer / missed
2. **If/Else:** is this an existing contact? Create one if not
3. **Add Tag:** `missed-call`
4. **Send SMS** (template below)
5. **Create Task** for the team to call back within the hour
6. **Wait** 10 minutes → **If/Else:** did they reply? If not, notify the owner

## SMS template
> Hi, this is {{custom_values.business_name}}. Sorry we missed your call! What can we help with? You can reply here or book a time: {{custom_values.booking_link}}

## Tips
- Keep it short and human. Ask one open question.
- Pair with a voice AI receptionist if you get after-hours calls.
- Make sure the number is A2P-registered (US) so the text delivers.

## Common mistakes
- Texting landlines (the text will fail). Handle the failure branch.
- Texting your own team members or existing customers who are mid-conversation.
- No human follow-up task, so the automation becomes the whole experience.
