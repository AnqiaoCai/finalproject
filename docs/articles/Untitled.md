# Association between BMI and Diabetes Status Among Adults Aged 40 and Older

## Abstract

motivation + indication of results

## Objectives

**Research Question:** Is BMI associated with diabetes status among
adults aged 40 and older?

This analysis aims to examine the association between BMI and diabetes
status among adults aged 40 and older using the `NHANES` dataset. I will
compare the association before and after adjusting for potential
confounding variables, such as age, gender, and income, to assess
whether accounting for these factors changes the estimated association.

## Data Provenance

The data comes from the `NHANES` data in the R package `NHANES`. This is
survey data collected by the US National Center for Health Statistics
(NCHS). `NHANES` includes 10000 rows of data resampled from the
`NHANESraw` to reduce oversampling effects and 77 variables for the
2009-2010 and 2011-2012 sample years. The adaptation is for educational
purpose.

Relevant documentations:

NHANES website: https://www.cdc.gov/nchs/nhanes/index.html

Package `NHANES`:
https://cran.r-project.org/web/packages/NHANES/refman/NHANES.html

## Descriptive Statistics

Code

``` r

packageVersion("NHANES")
```

    [1] '2.1.4'

Code

``` r

?NHANES::NHANES
library(NHANES)
data("NHANES")
```

## Analysis and Findings

## Discussion and Limitations

## References

## 

Code

``` r

1 + 1
```

    [1] 2
