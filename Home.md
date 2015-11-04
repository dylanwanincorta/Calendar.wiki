# Overview

The Date table described can be used to roll up your information at various levels.

You can view data by date, by week, by month, by quarter, by year.

You just need to join your date column with the gn_date column (Gregorian Date)

# Rolling Period Report

A rolling period report is a report that show a fixed number of periods, backward from the current time. For example, Last three years, Last six months, Last 20 days, etc. 

The assumption is that the recent data is more relevant and the user would like to monitor closely.

For creating the rolling period reports, you can use the YEAR_SEQ, MONTH_SEQ, or WEEK_SEQ as part of the filter criteria.

You just need to create a formula column using these formula:

    $CURRENT_YEAR_SEQ-DATE.YEAR_SEQ  

and add it as a filter:  

    $CURRENT_YEAR_SEQ-DATE.YEAR_SEQ <= 3

# Comparison of the current period with the prior period

A report that compare the current period with the prior period is for showing the growth or downward trend.

You can compare the changes over dates, months, or years.

The data from this period and from the prior period will be shown side by side.

## How to create a period to period comparison report?

1. The create such reports, you need to first determine the frequency you would like to compare.  
2. Once you determine the range, you need to join your fact table that include the measure to the appropriate the date column.  For example, if you want to compare the sales figure of every year with it prior year, create an alias for the sales table and join to the date table using the YEAR_AGO_DATE.
3. Show the measure from the new alias table with the base table (or another alias)
















