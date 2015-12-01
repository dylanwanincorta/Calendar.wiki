## Definition

The GL_DATE_PERIOD_MAP table stores the correlation between dates and non-adjusting periods for each accounting calendar and period type combination.
There is always a one-to-one correspondence between dates and non-adjusting periods since your accounting calendar must not have any gap or overlap between non-adjusting periods.

## How to populate this table

This table is populated by this script:
$GL_TOP/admin/sql/gluabcal.sql


## Validate the data in this table
The Oracle Report - "Other - Calendar Validation Report" validate the data in these tables:

* GL_PERIODS
* GL_PERIOD_STATUSES
* PA_PERIODS
* GL_DATE_PERIOD_MAP