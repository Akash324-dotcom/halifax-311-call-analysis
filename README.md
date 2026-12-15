# Halifax 311 Call Centre Analysis

[Read the one-page memo](docs/memo.pdf)

Analysis of about 4 million Halifax 311 call records (January 2017 to December 2026) to find what takes the most agent time, which queues lose the most callers, when demand is highest, and how many agents the call centre needs in 2027.

## Questions

1. Which topics take the most agent time?
2. Which queues have the most abandoned calls?
3. At what hours and on which days are calls highest?
4. How have calls changed by year and by month?
5. How many calls should we expect in 2027?
6. How many agents should be scheduled in each hour?

## Data

- Source: Halifax 311 "Call Details" open data (Halifax Open Data portal).
- Raw file: 5,058,110 rows.
- Cleaning: removed exact duplicate rows, then 99 impossible rows (negative talk time or duration, talk time over 4 hours). The cleaned table has 4,058,504 rows.
- Topic labels: several wrap-up labels were renamed over the years (for example, different Tax and Parking labels). I merged labels that refer to the same topic. This is my conclusion from the dates in the data, not an official city list.
- The raw CSV is about 447 MB and is not stored in this repo.

## Key findings

- **Agent time:** Tax calls take the most agent time, about 32,471 agent hours, at about 286 seconds per call. That is about 70% longer per call than Transit calls (about 182 seconds).
- **Abandoned calls:** 4.4% of calls are abandoned overall. The Transit queue is highest at 8.0%, followed by All Other at 7.6% and After Hours and Special Event at 7.1%.
- **Yearly volume:** about 420,000 calls a year since 2021. The lowest year is 2021 (365,713) and the highest is 2017 (456,158).
- **Busiest time:** 10 am is the busiest hour for calls that need an agent (232,247 calls). July to October are the busiest months.
- **2027 forecast:** about 419,000 calls (average of 2023, 2024 and 2025), with July the busiest month at about 41,100 calls.
- **Staffing:** on a July weekday, about 11 to 12 agents from 10 am to 3 pm, starting at 8 agents at 8 am and falling to 3 agents by 6 pm.

## Charts

![Calls per year](notebooks/calls_per_year.png)

![Forecast calls per month, 2027](notebooks/forecast_by_month.png)

![Recommended agents per hour](notebooks/agents_per_hour.png)

## Limitations

- From July 17, 2024 the call times in the data are shifted by 7 to 8 hours. Hourly results therefore use only calls before that date. This is my conclusion from the pattern of the data.
- 2026 data ends on December 5, so 2026 is a partial year and is left out of the forecast.
- Abandoned calls have no topic, so abandonment is measured by queue, not by topic.
- The forecast is a simple three-year average. The staffing numbers use 2023 talk time, weekdays only, and a 20% buffer that I chose.
- Weekends and language-specific queues were not modelled.

## How to run

1. Install Python with `pandas` and `matplotlib`.
2. Download the Halifax 311 Call Details CSV from the Halifax Open Data portal and place it where the notebook expects it.
3. Open `notebooks/01_load_and_clean.ipynb` and run the cells from top to bottom.