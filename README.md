# Formula 1: Consistency and the Value of Starting First (Excel)

## Business problem
A team wants to know which drivers and teams perform consistently, and how much the starting position matters.

## Dataset
[Formula 1 World Championship (Kaggle)](https://www.kaggle.com/datasets/rohanrao/formula-1-world-championship-1950-2020): five related files, 1950–2024, 26,759 result rows. Sprint races are not included.

## Questions
1. Which drivers reach the podium most often?
2. Which teams perform most consistently?
3. How much does starting position matter?
4. How has the leading team's dominance changed?
5. Who beats their teammate most often, which separates driver skill from car speed?
6. How does the driver ranking change when priorities change?

## Tools
Excel (COUNTIFS, SUMIFS, SUMPRODUCT, AVERAGEIFS, INDEX/MATCH, LARGE, data validation, conditional formatting, weighted scoring, charts). Python (pandas, openpyxl) for joining, cleaning and building the workbook, with AI assistance.

## Cleaning
- Joined five files using their ID columns.
- Removed failed-to-qualify and withdrawn entries.
- Kept one row per driver per race (24,967 rows).

## Key findings
- The driver starting first won 43.0% of the time, against 23.9% from second.
- Starting first led to a podium 64.5% of the time.
- Among drivers with 50+ races, Fangio has the highest podium rate (68.6%), then Hamilton (56.7%).
- Among teams with 200+ car entries, Mercedes has the highest podium rate per car (45.9%).
- In 2023, Red Bull won 21 of 22 races (95.5%). In 2024 the leading team's share was 37.5%.

## Advanced analysis
- Teammate battles: compares drivers in the same team and race, where both were classified.
- Weighted scorecard: ranks drivers on four measures with adjustable weights. With weights of 40, 15, 35 and 10, the top three are Fangio, Verstappen and Hamilton.
- Sensitivity test: with weights of 20, 40, 30 and 10, the top three stay the same, but several modern drivers move up, partly because older cars retired more often.

## Recommendations
- Teams: give qualifying performance high priority, as front-row starts are strongly linked to winning.
- Judge drivers on rates as well as total wins, because career lengths differ.
- Review finish rate alongside speed, since retirements cost results.

## Limitations
Starting position and winning are linked, but faster cars tend to get both. Rules and season lengths changed over time.

## Dashboard
![Dashboard](f1_dashboard.png)
