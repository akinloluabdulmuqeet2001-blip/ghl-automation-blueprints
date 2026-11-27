# 4. Review requests

**Goal:** ask happy customers for a Google review at the right moment.

## Trigger
- Opportunity moved to `Won` / `Job Completed`, or Appointment Status = Showed

## Actions
1. **Wait** a few hours to 1 day (long enough that the work is done, short enough to be fresh)
2. **Send SMS** with a satisfaction check (see template)
3. **If/Else on reply or link click:**
   - Positive → send the Google review link
   - Negative → **Internal Notification** to the owner, create a task, and do **not** push a public review link
4. **Wait** 3 days → one gentle reminder if no review link click

## SMS template
> Hi {{contact.first_name}}, thanks for choosing {{custom_values.business_name}}! How did we do? Reply 1-5 (5 = great).

## Follow-up (positive)
> Glad to hear it! Would you mind sharing that on Google? It really helps a small business: {{custom_values.review_link}}

## Notes
- Follow each platform's review policies. Don't offer incentives for reviews and don't gate reviews in a way that violates platform rules. When in doubt, send everyone the link and use the satisfaction check only to route *service recovery* internally.
- Keep the link as a custom value.
