# GoHighLevel Automation Blueprints

Step-by-step, documented workflow blueprints for **service businesses** (home services, HVAC, real estate, coaching, clinics) built in [GoHighLevel](https://www.gohighlevel.com/).

Each blueprint lists the trigger, actions, message templates, and the mistakes I see most often. They are tool-agnostic descriptions you can rebuild in your own sub-account. No client data is included.

## Blueprints

| # | Blueprint | Goal |
|---|---|---|
| 1 | [Speed-to-lead](blueprints/01-speed-to-lead.md) | Respond to new leads within a minute |
| 2 | [Missed-call text-back](blueprints/02-missed-call-text-back.md) | Recover leads that called and didn't get through |
| 3 | [Appointment reminders & no-show recovery](blueprints/03-appointment-reminders.md) | Cut no-shows |
| 4 | [Review requests](blueprints/04-review-requests.md) | Turn happy customers into Google reviews |
| 5 | [Lead reactivation](blueprints/05-lead-reactivation.md) | Re-engage old, cold leads |

## Before you build anything

- **Compliance first.** Only message people who gave consent, include opt-out language, and respect quiet hours.
- **US numbers:** complete A2P 10DLC brand and campaign registration before sending SMS at volume, or messages may be filtered.
- **Test in a sandbox contact** (your own phone and email) before turning a workflow on.
- **Use custom values** for business name, phone, booking link, and review link so one change updates everything.

## Conventions used in these docs

- **Trigger** = what starts the workflow
- **Action** = a step inside the workflow
- `{{contact.first_name}}` style merge fields follow GoHighLevel's naming

## About

Maintained by [Muqeet](https://github.com/akinloluabdulmuqeet2001-blip). I've delivered 80+ systems on GoHighLevel. [Book a call](https://calendly.com/akinloluabdulmuqeet-consultant).

License: MIT
