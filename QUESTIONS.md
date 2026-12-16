# Business Questions

The questions this dashboard answers. Each question becomes one visual (or a small group of visuals) in the report.

## Selected questions

| # | Question | Table | Columns |
|---|---|---|---|
| 1 | What percentage of readings trigger an alert? | health_monitoring | Alert Triggered |
| 2 | Which vital sign goes out of range most often: heart rate, blood pressure, glucose or oxygen? | health_monitoring | The four Below/Above Threshold columns |
| 3 | How many falls happened, and where in the home? | safety_monitoring | Fall Detected, Location |
| 4 | How serious are falls (impact level), and how long do people stay inactive afterwards? | safety_monitoring | Impact Force Level, Post-Fall Inactivity Duration |
| 5 | Which reminder type is ignored most often? | daily_reminder | Reminder Type, Acknowledged |
| 6 | Do people with health alerts also have more falls? | health_monitoring, safety_monitoring | Device-ID/User-ID, Alert Triggered, Fall Detected |
| 7 | Is the caregiver notified after every fall? | safety_monitoring | Fall Detected, Impact Force Level, Caregiver Notified |

## Status

- [x] 1. Alert rate
- [x] 2. Vital signs out of range
- [x] 3. Falls by location
- [x] 4. Fall severity and inactivity
- [x] 5. Ignored reminders
- [x] 6. Health alerts vs falls
- [x] 7. Caregiver notified after falls

## Ideas for later

- When an alert is triggered, how often is the caregiver notified?
- At what time of day do alerts happen most?
- What percentage of reminders are sent, and what percentage are acknowledged?
