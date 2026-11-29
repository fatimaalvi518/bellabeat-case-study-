# Bellabeat Case Study: How Smart Device Trends Can Guide Marketing

Google Data Analytics Certificate capstone project.

## Business Task

Analyse FitBit usage trends and apply them to Bellabeat's Leaf tracker to guide marketing strategy.

## Data Source

[FitBit Fitness Tracker Data](https://www.kaggle.com/datasets/arashnic/fitbit) (Kaggle, CC0 public domain, via Mobius), covering 12 April to 12 May 2016.

- **33 users** with daily activity data (940 rows)
- **24 users** with sleep data (413 rows)

**Limitations:** small sample, no gender or age data (Bellabeat targets women), data is from 2016, and it covers only one month.

## Data Cleaning

Done in Python (pandas) in [bellabeat_analysis.ipynb](bellabeat_analysis.ipynb):

- Checked for missing values: none found
- Removed 3 duplicate sleep records
- Removed 77 days with 0 steps (device not worn), leaving 863 days
- Converted text dates to datetime
- Added day of week, total active minutes, sedentary hours, hours asleep and minutes awake in bed
- Merged activity and sleep by user and date: 410 matching days from 24 users

## Key Findings

**1. Users spend about 79% of their tracked day sedentary.** That is about 16 hours a day (956 minutes), against only 23 very active minutes. Most movement is light activity (about 3.5 hours).

![Activity levels](images/activity_levels.png)

**2. No day of the week reaches 10,000 steps.** The average is about 8,300 steps a day. Tuesday and Saturday are highest (about 8,900) and Sunday is lowest (about 7,600).

![Steps by day of week](images/steps_by_day.png)

**3. More steps means more calories burned.** Steps and calories have a moderate positive correlation of 0.56. Users burn about 2,360 calories a day on average.

![Steps vs calories](images/steps_vs_calories.png)

**4. More sitting is linked to less sleep.** Sedentary minutes and minutes asleep have a moderate negative correlation of -0.60. Average sleep is about 7 hours, with about 39 minutes awake in bed.

![Sedentary minutes vs sleep](images/sedentary_vs_sleep.png)

**5. Users wear the device consistently but skip sleep tracking.** 25 of 33 users tracked 21+ days, but only 24 of 33 ever logged sleep.

![Tracking consistency](images/tracking_consistency.png)

## Top 3 Recommendations

1. **Sedentary nudges.** Use the Bellabeat app to send gentle move reminders during long sitting periods, timed to users' daily routines.
2. **Lead with sleep.** Market Leaf's sleep tracking and promote the Bellabeat membership as personalised sleep and wellness coaching.
3. **Make Leaf easy to wear 24/7.** 27% of users (9 of 33) never tracked sleep. Market Leaf's jewellery design as comfortable enough to wear to bed, and add sleep-tracking reminders.

## Files

- [bellabeat_presentation.pdf](bellabeat_presentation.pdf): slide deck with findings and recommendations
- [bellabeat_analysis.ipynb](bellabeat_analysis.ipynb): Python notebook with cleaning, analysis and charts
- [data/](data/): raw FitBit CSV files and the per-user summary (bellabeat_summary.csv)
- [images/](images/): charts exported from the notebook
