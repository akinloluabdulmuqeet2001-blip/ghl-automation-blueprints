# 1. Speed-to-lead

**Goal:** contact every new lead within about a minute, any hour, and give them an easy way to book.

## Trigger
- Form Submitted (website / landing page form), or Facebook/Instagram lead form, or Inbound webhook

## Actions
1. **Create/Update Contact** (map name, phone, email, source)
2. **Add Tag:** `new-lead`
3. **Create Opportunity** in pipeline stage `New Lead`
4. **Send Internal Notification** (SMS/email) to the owner or sales rep with name, phone, and what they asked for
5. **Send SMS** immediately (see template)
6. **Send Email** (see template)
7. **Wait** 5 minutes → **If/Else:** has the contact replied or booked?
   - Yes → Remove from workflow, move stage
   - No → **Wait** 1 day → second SMS → **Wait** 2 days → final email

## SMS template
> Hi {{contact.first_name}}, this is {{custom_values.business_name}}. Thanks for reaching out! Want to grab a time? {{custom_values.booking_link}} Or reply here with any questions. Reply STOP to opt out.

## Email template
**Subject:** Got your request, {{contact.first_name}}

> Hi {{contact.first_name}},
>
> Thanks for contacting {{custom_values.business_name}}. The fastest way to get on the calendar is here: {{custom_values.booking_link}}
>
> If you'd rather talk first, just reply to this email.
>
> {{user.name}}

## Common mistakes
- No stop condition: leads who already replied keep getting automated texts. Always add a reply check (Customer Replied trigger or If/Else).
- Sending outside business hours with no quiet-hours rule.
- Notifications that don't include the lead's phone number.
- Hardcoding the booking link in five places instead of a custom value.
