# 3. Appointment reminders & no-show recovery

**Goal:** reduce no-shows and rebook the ones that happen.

## Trigger
- Appointment Status = Confirmed / Booked (calendar trigger)

## Reminder sequence
| When | Channel | Purpose |
|---|---|---|
| Immediately | SMS + Email | Confirmation with date, time, address/link |
| 24 hours before | SMS | Reminder with reschedule link |
| 2 hours before | SMS | Final reminder |

Use **Wait → Event/Start Time** steps so timing is relative to the appointment, not to booking.

## SMS template (24h)
> Reminder: you're booked with {{custom_values.business_name}} tomorrow at {{appointment.start_time}}. Need to change it? {{appointment.reschedule_link}}

## No-show recovery
1. **Trigger:** Appointment Status = No Show
2. **Send SMS** within 15 minutes: "Sorry we missed you today. Want to pick a new time? {{custom_values.booking_link}}"
3. **Wait** 2 days → **If/Else:** rebooked? If not, send one email, then stop.
4. **Move opportunity** to `No Show` stage and tag `no-show`

## Common mistakes
- Reminders fire even after the contact cancels. Add cancel/reschedule handling that removes them from the workflow.
- Time zone mismatch between the calendar and the contact.
- Too many reminders. Three is enough.
