# DAX Measures

Model: star schema with `Facts_Tickets` and `Dim_Customer`, `Dim_Agent`, `Dim_Product`, `Dim_Priority`, `Dim_Date`. All measures are in the `_Measures` table.

## Core measures
```dax
Total Tickets = COUNTROWS(Facts_Tickets)

Resolved Tickets =
CALCULATE([Total Tickets], Facts_Tickets[Status] = "Resolved")

Breached Tickets =
CALCULATE([Total Tickets], Facts_Tickets[Status] = "Resolved",
          Facts_Tickets[SLA_Status] = "Breached")

SLA Met Tickets =
CALCULATE([Total Tickets], Facts_Tickets[Status] = "Resolved",
          Facts_Tickets[SLA_Status] = "Met")

SLA Breach % = DIVIDE([Breached Tickets], [Resolved Tickets])

Avg CSAT = AVERAGE(Facts_Tickets[Customer_Satisfaction])

Open Pending Tickets =
CALCULATE([Total Tickets], Facts_Tickets[Status] IN {"Open", "Pending"})

Avg Resolution Hrs = AVERAGE(Facts_Tickets[Resolution_Time_Hours])
```

## Benchmark and display measures
```dax
Overall Breach % =
IF([Total Tickets] > 0, CALCULATE([SLA Breach %], ALL(Dim_Date)))

Total Tickets Display = FORMAT([Total Tickets], "#,0")
```
FORMAT returns text, so it is used only in cards. Calculations and filters use the numeric measures.

## Support operations
```dax
Median Resolution Hrs = MEDIAN(Facts_Tickets[Resolution_Time_Hours])

Standard Target Hrs = AVERAGE(Dim_Priority[Standard_Target_Hours])

Critical High Breach % =
CALCULATE([SLA Breach %], Facts_Tickets[Priority] IN {"Critical", "High"})
```

## Customer insights
```dax
CSAT SLA Met =
CALCULATE([Avg CSAT], Facts_Tickets[SLA_Status] = "Met")

CSAT SLA Breached =
CALCULATE([Avg CSAT], Facts_Tickets[SLA_Status] = "Breached")

CSAT Gap = [CSAT SLA Met] - [CSAT SLA Breached]

Low CSAT % =
DIVIDE(
    CALCULATE([Total Tickets], Facts_Tickets[Customer_Satisfaction] IN {1, 2}),
    CALCULATE([Total Tickets], Facts_Tickets[Customer_Satisfaction] IN {1, 2, 3, 4, 5})
)
```

## Calculated table and columns
```dax
Dim_Date =
ADDCOLUMNS(
    CALENDAR(DATE(2026, 1, 1), DATE(2026, 12, 31)),
    "Year", YEAR([Date]),
    "Month Number", MONTH([Date]),
    "Month", FORMAT([Date], "MMM"),
    "Month Year", FORMAT([Date], "MMM YYYY"),
    "Year Month", FORMAT([Date], "YYYY-MM"),
    "Weekday", FORMAT([Date], "ddd")
)
```
`Priority Order` and `CSAT Bucket` are columns used for sorting and the CSAT donut.
