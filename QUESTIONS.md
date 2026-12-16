# Business Questions

The questions this dashboard answers. Each question becomes one visual (or a small group of visuals) in the report.

## Selected questions

| # | Question | Table | Columns | Power BI skill |
|---|---|---|---|---|
| 1 | What percentage of readings trigger an alert? | health_monitoring | Alert Triggered | First DAX measure, card visual |
| 2 | Which vital sign goes out of range most often: heart rate, blood pressure, glucose or oxygen? | health_monitoring | The four Below/Above Threshold columns | Comparing several columns in one bar chart |
| 3 | How many falls happened, and where in the home? | safety_monitoring | Fall Detected, Location | Filtering and charting by category |
| 4 | How serious are falls (impact level), and how long do people stay inactive afterwards? | safety_monitoring | Impact Force Level, Post-Fall Inactivity Duration | Averages, custom sort order |
| 5 | Which reminder type is ignored most often? | daily_reminder | Reminder Type, Acknowledged | Percentage measure by category |
| 6 | Do people with health alerts also have more falls? | health_monitoring, safety_monitoring | Device-ID/User-ID, Alert Triggered, Fall Detected | Relationships between tables |

## Status

- [ ] 1. Alert rate
- [ ] 2. Vital signs out of range
- [ ] 3. Falls by location
- [ ] 4. Fall severity and inactivity
- [ ] 5. Ignored reminders
- [ ] 6. Health alerts vs falls

## Ideas for later

- When an alert is triggered, how often is the caregiver notified?
- At what time of day do alerts happen most?
- After a fall, is the caregiver always notified?
- What percentage of reminders are sent, and what percentage are acknowledged?
