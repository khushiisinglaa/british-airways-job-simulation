# British Airways Data Science Job Simulation (Forage)

## Files

| Task | Summary | Code |
|---|---|---|
| Task 1 | [Task1.pdf](Task1.pdf) | [task1.ipynb](task1.ipynb) |
| Task 2 | [Task2.pdf](Task2.pdf) | [task2.ipynb](task2.ipynb) |

## Task 1: Lounge Eligibility Model

A lookup table that estimates how many passengers can use each lounge tier at Terminal 3.

Flights are grouped by haul (short or long) and time of day. AM means morning. PM means lunchtime, afternoon and evening.

| Group | Tier 1 | Tier 2 | Tier 3 |
|---|---|---|---|
| Short-haul AM | 0.34% | 4.36% | 16.74% |
| Short-haul PM | 0.35% | 4.42% | 16.91% |
| Long-haul AM | 0.21% | 2.79% | 10.63% |
| Long-haul PM | 0.20% | 2.71% | 10.38% |

Percentages are eligible passengers divided by total seats, assuming full flights. Tier 1 is a possible future lounge at Terminal 3.

## Task 2: Predicting Customer Bookings

A Random Forest model that predicts whether a customer will complete a booking.

### Steps
1. Explored the data.
2. Changed text columns into numbers.
3. Trained a Random Forest with balanced class weights.
4. Tested it with 5-fold stratified cross-validation.
5. Checked feature importance.

### Results

| Metric | Score |
|---|---|
| Accuracy | 0.665 |
| Precision | 0.240 |
| Recall | 0.570 |
| ROC AUC | 0.673 |

### Findings
- Important factors include length of stay, purchase lead, flight duration and flight hour.
- The model finds 57% of customers who book, but has many false alarms.
- Next step: add customer data, such as website activity.

## Tools
Python, pandas, scikit-learn, matplotlib, Apple Numbers

## Certificate
[View my certificate](britishairwayscertificate.pdf)
