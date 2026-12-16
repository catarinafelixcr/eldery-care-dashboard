# Elderly Care Dashboard

My first Power BI project. I wanted to learn how Power BI works from start to finish, so I picked a dataset about elderly care monitoring and built a one-page dashboard.

![Dashboard demo](images/dashboard-demo.gif)

## Data

[AI for Elderly Care and Support](https://www.kaggle.com/datasets/suvroo/ai-for-elderly-care-and-support) from Kaggle. Three CSV files with 10,000 rows each, one row per device:

- `health_monitoring.csv`: heart rate, blood pressure, glucose and oxygen, and whether each reading triggered an alert
- `safety_monitoring.csv`: falls, how hard the impact was, which room, and how long the person stayed still afterwards
- `daily_reminder.csv`: medication, exercise, hydration and appointment reminders, if they were sent and if the person acknowledged them

## What I did

- Cleaned the data in Power Query: split blood pressure ("136/79 mmHg") into two number columns, removed an empty column and replaced "-" in the impact level
- Linked the three tables by device ID

![Data model](images/data-model.png)

- Wrote DAX measures for the alert rate, number of falls, time inactive after a fall and ignored reminders
- Made a small table with the four vital signs so they could go in one bar chart
- Saved it as a Power BI Project (.pbip) so the changes show up in Git

The questions I wanted to answer are in [QUESTIONS.md](QUESTIONS.md).

## What I found

- 74% of health readings trigger an alert. That's a lot, so the thresholds are probably very strict.
- Blood pressure goes out of range most often (36% of readings).
- Low-impact falls are never reported to a caregiver. That's 150 of the 499 falls, and people still stay on the floor around 5 minutes after them.
- Falls are spread almost evenly across rooms, and people with health alerts don't fall more. The differences are small everywhere, so the data might be partly random.

## How to open it

Clone the repo and open `elderly-care-dashboard.pbip` in Power BI Desktop (Windows only).

The CSV paths still point to my computer, so you'll need to change them: Transform data > Data source settings > Change source, and pick the files in the `dataset` folder.
