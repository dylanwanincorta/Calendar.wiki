## Overview

R does not use the row by row process.
Generating rows in R is very simple.

a <= 1:20479

This command generates the vector with 20479 elements!

## Plan

Use the same approach as running SQL on Oracle:

1. Generate the seeded rows.
2. Call the conversion API to convert each to a date.
3. Get the attributes of the date using R packages.

  