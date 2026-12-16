# Association between BMI and Diabetes Status Among Adults Aged 40 and Older

## Abstract

A study mentioned that BMI is a powerful and modifiable risk factor for
diabetes([Narayan et al. 2007](#ref-Narayan2007)). This motivates me to
explore the relationship between BMI and diabetes status among adults
aged 40 and older using NHANES data. I use logistic regression to
examine this association before and after adjusting for age, gender, and
income. The results show that higher BMI is associated with higher odds
of diabetes, with little change after adjustment.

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

- [NHANES website](https://www.cdc.gov/nchs/nhanes/index.html)

- [Package
  `NHANES`](https://cran.r-project.org/web/packages/NHANES/refman/NHANES.html)

## Data Preparation

### Checking Repeated IDs

I subset the dataset to the target age group, adults aged 40 and older.
There are 2879 unique participants with 4541 records. There are 3,417
distinct rows, indicating that some records with the same ID differ for
at least one variable. Thus, I need to check whether these differences
involve the variables needed for the analysis. As the proposal stated, I
use BMI as the exposure, diabetes status as the outcome, age, income and
gender as potential confounders. After checking this, I find that all
records under the same ID have identical values for these variables.

Code

``` r

library(NHANES)
library(dplyr)
```

    Attaching package: 'dplyr'

    The following objects are masked from 'package:stats':

        filter, lag

    The following objects are masked from 'package:base':

        intersect, setdiff, setequal, union

Code

``` r

data("NHANES")
age40 <- NHANES %>% filter(Age >= 40)
n_distinct(age40$ID)
```

    [1] 2879

Code

``` r

nrow(age40)
```

    [1] 4541

Code

``` r

nrow(distinct(age40))
```

    [1] 3417

Code

``` r

analysis_needed <- age40 %>% select(ID, SurveyYr, BMI, Diabetes, Age, Gender, HHIncomeMid)
checking <- analysis_needed %>% distinct() %>% count(ID, name = "diff_versions")
table(checking$diff_versions)
```

       1
    2879 

### Checking Missing Values

Among the 4,541 records, BMI is missing in 49 records (1.08%), diabetes
in 2 records (0.04%), and income in 385 records (8.48%). Age and gender
have no missing values.

Code

``` r

colSums(is.na(analysis_needed))
```

             ID    SurveyYr         BMI    Diabetes         Age      Gender
              0           0          49           2           0           0
    HHIncomeMid
            385 

Code

``` r

round(colMeans(is.na(analysis_needed)) * 100, 2)
```

             ID    SurveyYr         BMI    Diabetes         Age      Gender
           0.00        0.00        1.08        0.04        0.00        0.00
    HHIncomeMid
           8.48 

First, I check the pattern of BMI missingness. Records with missing BMI
have a higher mean age, higher percentage of males, higher percentage of
diabetes, and lower median income. Therefore, I cannot assume that BMI
is missing completely at random.

Code

``` r

analysis_needed %>%
  group_by(BMI_missing = is.na(BMI)) %>%
  summarise(
    n = n(),
    mean_age = mean(Age),
    percent_male = mean(Gender == "male") * 100,
    percent_diabetes = mean(Diabetes == "Yes", na.rm = TRUE) * 100,
    median_income = median(HHIncomeMid, na.rm = TRUE)
  )
```

    # A tibble: 2 × 6
      BMI_missing     n mean_age percent_male percent_diabetes median_income
      <lgl>       <int>    <dbl>        <dbl>            <dbl>         <int>
    1 FALSE        4492     57.6         48.7             15.1         60000
    2 TRUE           49     63.7         57.1             22.4         40000

Second, I check the pattern of income missingness. Records with missing
income have similar mean age, mean BMI, and percentage of diabetes to
those with observed income. However, the percentage of male is lower.
Therefore, I cannot assume that income is missing completely at random.

Code

``` r

analysis_needed %>%
  group_by(income_missing = is.na(HHIncomeMid)) %>%
  summarise(
    n = n(),
    mean_age = mean(Age),
    mean_BMI = mean(BMI, na.rm = TRUE),
    percent_male = mean(Gender == "male") * 100,
    percent_diabetes = mean(Diabetes == "Yes", na.rm = TRUE) * 100
  )
```

    # A tibble: 2 × 6
      income_missing     n mean_age mean_BMI percent_male percent_diabetes
      <lgl>          <int>    <dbl>    <dbl>        <dbl>            <dbl>
    1 FALSE           4156     57.6     29.1         49.3             15.1
    2 TRUE             385     58.5     28.7         43.4             15.9

After analyzing the missing values, I decided to use only records with
complete information for all variables instead of multiple imputation.
This approach uses observed values without estimating missing values.
However, excluding incomplete records may introduce selection bias
because participants with missing data may have different values from
those completed records. After dropping missing values, the final
dataset has 4111 records.

Code

``` r

full_data <- analysis_needed %>%
  filter(!is.na(BMI), !is.na(Diabetes), !is.na(Age), !is.na(Gender), !is.na(HHIncomeMid))
nrow(full_data)
```

    [1] 4111

## Descriptive Statistics

From this table, we can see that patients with diabetes has higher mean
BMI, mean age and percentage of male but lower median income.

Code

``` r

full_data %>%
  group_by(Diabetes) %>%
  summarise(
    n = n(),
    mean_BMI = mean(BMI),
    mean_age = mean(Age),
    percent_male = mean(Gender == "male") * 100,
    median_income = median(HHIncomeMid)
  )
```

    # A tibble: 2 × 6
      Diabetes     n mean_BMI mean_age percent_male median_income
      <fct>    <int>    <dbl>    <dbl>        <dbl>         <dbl>
    1 No        3493     28.5     56.6         48.2         60000
    2 Yes        618     32.5     62.4         54.9         40000

The boxplot shows that the group with diabetes has a higher median BMI
and a larger IQR than the group without diabetes. However, the BMI
distributions overlap substantially, and both groups have BMI outliers.

Code

``` r

library(ggplot2)
ggplot(full_data, aes(x = Diabetes, y = BMI)) +
  geom_boxplot() +
  labs(
    x = "Diabetes Status",
    y = "BMI",
    title = "BMI by Diabetes Status") +
  theme_minimal()
```

![](Association-between-BMI-and-Diabetes-Status-Among-Adults-Aged-40-and-Older_files/figure-html/unnamed-chunk-8-1.png)

## Analysis and Findings

I use logistic regression to examine the association between BMI and
diagnosed diabetes. The first model includes BMI only. The second model
adjusts for age, gender, and median income.

In the unadjusted model, each 1-unit increase in BMI is associated with
9.1% higher odds of diabetes. After adjustment, each 1-unit increase in
BMI is associated with approximately 10% higher odds of diabetes. This
shows that higher BMI is associated with higher odds of diabetes, even
after adjusting the confouding variables. Adjusting for these
confounding variables makes little difference to the estimated
association.

Code

``` r

model1 <- glm(Diabetes ~ BMI, data = full_data, family = binomial)
model2 <- glm(Diabetes ~ BMI + Age + Gender + HHIncomeMid, data = full_data, family = binomial)
round(exp(cbind(OR = coef(model1), confint(model1))), 3)
```

    Waiting for profiling to be done...

                   OR 2.5 % 97.5 %
    (Intercept) 0.013 0.008  0.019
    BMI         1.091 1.077  1.105

Code

``` r

round(exp(cbind(OR = coef(model2), confint(model2))), 3)
```

    Waiting for profiling to be done...

                   OR 2.5 % 97.5 %
    (Intercept) 0.001 0.000  0.002
    BMI         1.100 1.085  1.115
    Age         1.045 1.037  1.053
    Gendermale  1.626 1.351  1.959
    HHIncomeMid 1.000 1.000  1.000

## Conclusion

Among adults aged 40 and older in this dataset, higher BMI is associated
with higher odds of diabetes. In the unadjusted model, each 1-unit
increase in BMI is associated with 9.1% higher odds of diabetes. After
adjusting for confouding variables, including age, gender, and income,
each 1-unit increase in BMI is associated with approximately 10% higher
odds of diagnosed diabetes. Adjustment makes little difference to the
estimated association.

## Limitations

1.  Excluding records with missing values may introduce selection bias
    if participants with missing data differ from those included in the
    analysis

2.  This is a cross-sectional analysis, so it cannot establish whether
    higher BMI causes diabetes.

3.  Some participants appear more than once in the dataset, but the
    models treat all records as independent. Repeated records from the
    same participant do not provide independent information. Treating
    them as independent may underestimate standard errors and produce
    confidence intervals that are too narrow.

## References

Narayan, K. M. V., James P. Boyle, Theodore J. Thompson, Edward W.
Gregg, and David F. Williamson. 2007. “Effect of BMI on Lifetime Risk
for Diabetes in the u.s.” *Diabetes Care* 30 (6): 1562–66.
<https://doi.org/10.2337/dc06-2544>.
