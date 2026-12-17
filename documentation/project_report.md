# Project Report: Customer Support & Service Performance Analytics

## 1. Objective

Analyze 10,000 customer support tickets (Jan to Sep 2026) to find where SLA performance is failing, how large the problem is, what is associated with low customer satisfaction (CSAT), and what management should do about it. The analysis is delivered as cleaned data, reproducible SQL, and a three-page Power BI dashboard.

## 2. Business Questions

1. How many tickets are resolved within SLA?
2. Which priority, product, issue type, team and agent have the most breaches?
3. What is associated with low CSAT?
4. Is performance improving or declining over time?
5. What should management change?

## 3. Approach

| Stage | Tool | What was done |
|---|---|---|
| 1. Profiling | Excel | Checked duplicates, blanks, inconsistent labels, invalid values, date logic and SLA logic. Raw data was left untouched. |
| 2. Cleaning | Excel and Python (Pandas) | Applied cleaning rules, created flag columns, converted dates, validated null counts and flag counts. |
| 3. Analysis | MySQL | Staging-table load, joins across 5 tables, aggregations, CTEs and window functions (LAG, RANK). |
| 4. Dashboard | Power BI | Star-schema data model, DAX measures and a 3-page interactive dashboard. |

Every key number was reproduced across tools (for example 61.6% breach and the 4.16 vs 2.95 CSAT gap in SQL and in Power BI).

## 4. Dataset

| Table | Rows | Role |
|---|---|---|
| tickets | 10,000 | Fact table |
| customers | 1,200 | Dimension |
| agents | 55 | Dimension |
| products | 6 | Dimension |
| sla_rules | 4 | Dimension |

## 5. Data Profiling and Cleaning Log

Principle followed: identify an anomaly, validate whether it is really an error, understand the business context, and only then correct, keep or flag it. Values were never invented.

| # | Issue | Rows | Decision | Reason |
|---|---|---|---|---|
| 1 | Duplicate Ticket_IDs (exact duplicate rows) | 25 extra rows | Removed (10,025 to 10,000) | Rows were identical |
| 2 | Priority "HIGH" vs "High" | 8 | Standardized to "High" | Capitalization inconsistency |
| 3 | Blank Resolved_Date and Resolution_Time_Hours | 1,573 | Kept blank | Valid: Open and Pending tickets are not resolved yet |
| 4 | Resolved tickets with missing CSAT | 83 | Flagged (`CSAT_Missing_Flag`), not filled | Scores cannot be invented |
| 5 | SLA status mismatch (time within target but status Breached) | 9 | Flagged (`SLA_Mismatch_Flag`), original kept | See section 6 |
| 6 | Blank Channel | 35 (30 Resolved, 5 Pending) | Filled with "Unknown", flagged (`Channel_Missing_Flag`) | Channel is a category; guessing would create false patterns |
| 7 | 45 empty columns from Excel export | n/a | Dropped in Python | Export artifact |
| 8 | Dates stored as text (day-month-year) | n/a | Converted to proper date types in Python, MySQL and Power BI | Needed for date calculations |

Checks that found no problem: Status, Channel and Issue_Type spelling, SLA_Target_Hours (no blank, zero or negative), Resolution_Time_Hours (no zero or negative), Created vs Resolved date order (0 invalid), Customer_Satisfaction range (1 to 5).

Reconciliation: 1,573 unresolved + 83 resolved-without-score = 1,656 blank CSAT values. Flag counts (83, 9, 35) match across Excel, Python and SQL.

## 6. SLA Mismatch Investigation

`SLA_Target_Hours` in the tickets table has 11 different values, but `SLA_Status` follows the 4 standard priority targets (Critical 4, High 8, Medium 24, Low 48 hours). Comparing status against the standard targets matched 9,997 of 10,000 rows. All SLA compliance in this project is measured against the standard targets.

Of the 9 flagged rows:

- 6 are explained by the different target column.
- 3 are rounding cases: the ticket was resolved a few seconds over the target (for example 24 hours 11 seconds), which displays as 24.00 hours after rounding. Verified in Excel with second-level timestamps.

`SLA_Status` was not changed. Open business question: which target is the official one, the standard target or the extended `SLA_Target_Hours`?

## 7. Findings

SLA breach % is calculated on resolved tickets only (8,427). Findings describe patterns in this dataset.

### 7.1 Overall SLA performance

61.6% of resolved tickets breached SLA (5,193 of 8,427; 3,234 met). Another 1,573 tickets are still open or pending.

### 7.2 By priority

| Priority | Resolved | Breach % | Median resolution (hrs) | Standard target (hrs) |
|---|---|---|---|---|
| Critical | 480 | 96.3 | 10.75 | 4 |
| High | 2,042 | 93.1 | 15.9 | 8 |
| Medium | 4,358 | 53.3 | 24.7 | 24 |
| Low | 1,547 | 32.8 | 41.5 | 48 |

Higher priority tickets are resolved faster, but the 4 and 8 hour targets are far below the typical resolution time, so breach is almost certain. Combined, Critical and High tickets breach at 93.7%.

### 7.3 By product and issue type

- DataSync has the highest product breach rate (69.9%); other products are 56.9% to 64.3%.
- DataSync's Critical/High share (31.7%) is similar to other products (28.6% to 31.9%), so priority mix does not explain it.
- Inside DataSync, Integration (72.4%), Data Sync (71.5%) and API Error (71.2%) drive the breach. These issue types appear only in DataSync, so product and issue type cannot be separated. 15 of 19 issue types appear in only one product.
- Feature Request has the highest breach rate overall (83.5%, 689 tickets) and the lowest CSAT (3.04). It appears in CloudCRM, WorkHub and InsightPro and is slow across every priority.

### 7.4 By team, experience, segment, channel and region

| Dimension | Breach % range |
|---|---|
| Agent experience | 60.7 to 62.6 | 
| Customer segment | 60.3 to 62.8 |
| Channel | 60.6 to 62.4 |
| Customer region | 60.7 to 63.7 |

The team-by-priority view in Power BI shows the same pattern: within each priority, all four teams are close (for example 94.9% to 100% for Critical), so priority drives breach, not team.

Technical Support handles about 50% of resolved tickets, which is a workload finding, not a performance one. Individual agents range from 50.7% to 69.0% breach (129 to 183 tickets each), which likely reflects ticket mix and small samples.

### 7.5 Customer satisfaction

| SLA status | Tickets | Avg CSAT |
|---|---|---|
| Met | 3,201 | 4.16 |
| Breached | 5,143 | 2.95 |

The overall average CSAT is 3.41 and about 19% of scored tickets rate 1 or 2. The gap between met and breached tickets (1.21 points) holds within every priority (Met about 4.1 to 4.2; Breached 2.42 for Critical to 3.22 for Low). Issue types with higher breach tend to have lower CSAT: Feature Request 3.04, API Error 3.24, Data Sync 3.25.

### 7.6 Trend (Jan to Sep 2026)

- Ticket volume is stable at about 1,000 to 1,180 per month.
- Monthly breach % ranges from 59.0% to 64.8%; monthly CSAT from 3.35 to 3.45. There is no clear improving or declining trend, so the problem is persistent.

### 7.7 Customer concentration

1,200 customers raised tickets, averaging 8.3 each. The top 10 raised 16 to 21 tickets with no sharp outlier.

## 8. Power BI Dashboard

### 8.1 Data model

Star schema: one fact table (`Facts_Tickets`) and five dimensions (`Dim_Customer`, `Dim_Agent`, `Dim_Product`, `Dim_Priority`, `Dim_Date`). All relationships are many-to-one with single-direction filtering; an additional inactive relationship on the resolved date shows the use of `USERELATIONSHIP`. All measures sit in a dedicated `_Measures` table. The full list is in [powerbi/dax_measures.md](../powerbi/dax_measures.md).

DAX concepts used: `CALCULATE`, `DIVIDE`, `COUNTROWS`, `AVERAGE`, `MEDIAN`, `IN`, `ALL`, `IF`, `SWITCH`, `FORMAT`.

### 8.2 Pages

| Page | Question it answers | Main visuals |
|---|---|---|
| 1. Executive Overview | What is happening? | KPI cards, monthly breach trend, CSAT distribution, breach by priority, tickets by product, key insights |
| 2. Support Operations | Where is the team struggling? | Median resolution vs SLA target, breach gauge, breach by product, highest-breach issue types, team and priority heatmap |
| 3. Customer and Issue Insights | What drives dissatisfaction? | CSAT when SLA met vs breached, CSAT by priority, monthly breach vs CSAT, lowest-CSAT issue types, top 10 customers |

![Executive Overview](../powerbi/page1_executive_overview.png.png) 

![Support Operations](../powerbi/page2_support_operations.png.png)

![Customer and Issue Insights](../powerbi/page3_customer_insights.png.png)

## 9. Recommendations

| # | Recommendation | Evidence |
|---|---|---|
| 1 | **Review Critical and High SLA targets.** Make them realistic or add capacity and a faster triage path for these tickets. | Breach 96.3% and 93.1%; typical resolution about 11 and 16 hours against 4 and 8 hour targets |
| 2 | **Give Feature Request tickets a separate workflow or SLA target.** | 83.5% breach, lowest CSAT (3.04), slow at every priority |
| 3 | **Investigate DataSync technical issues** (Integration, Data Sync, API Error) for product or process causes. | 69.9% product breach, about 71 to 72% on these issue types, not explained by priority mix |
| 4 | **Focus on ticket types and targets rather than individual teams or agents.** | No team, experience, segment, channel or region effect |
| 5 | **Monitor breach rate and CSAT together.** | Breached tickets score about 1.2 points lower |
| 6 | **Define the official SLA target** (standard vs extended) so reporting is consistent. | `SLA_Target_Hours` differs from the targets used for `SLA_Status` |
| 7 | **Complete CSAT collection** for all resolved tickets. | 83 resolved tickets have no score |

## 10. Notes on the Data

- Timestamps in the exported CSV are minute-level; the rounding cause of 3 SLA mismatches was verified in Excel with second-level data.
- 83 resolved tickets have no CSAT score and are excluded from CSAT averages.
- Critical tickets with SLA met number only 17, so that group's CSAT is not reliable.

## 11. Future Scope

- Forecast monthly ticket volume and seasonal spikes.
- Analyze ticket text (NLP) to uncover deeper root causes.
- Add cost per ticket and plan team capacity and workload balancing across priorities.
- Test revised Critical and High SLA targets and measure the effect.
- Refresh the dashboard live from the MySQL database.
- Track repeat customer issues and CSAT recovery over time.
