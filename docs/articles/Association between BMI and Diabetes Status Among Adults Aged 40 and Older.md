# Association between BMI and Diabetes Status Among Adults Aged 40 and Older

## Abstract

A study mentioned that BMI is a powerful and modifiable risk factor for
diabetes([Narayan et al. 2007](#ref-Narayan2007)). This suggests that
BMI is a useful indicator for identifying people at higher risk of
diabetes. This motivates me to explore the relationship between BMI and
diabetes status among adults aged 40 and older using NHANES data. The
result of this study may be helpful for diabetes screening and
prevention.

In the analysis, I use logistic regression to examine the association
between BMI and Diabetes Status. I also compare the results of adjusted
and unadjusted models to find out whether accounting for potential
confounders, including age, gender and income, changes the estimated
association. The results show that higher BMI is associated with higher
odds of diabetes, with little change after adjustment. Each 1-unit
increase in BMI is associated with 10% higher odds of diabetes. The OR
changes little after adjusting, from 1.091 to 1.1.

## Objectives

**Research Question:** Is BMI associated with diabetes status among
adults aged 40 and older?

This analysis aims to examine the association between BMI and diabetes
status among adults aged 40 and older using the `NHANES` dataset. I will
compare the association before and after adjusting for potential
confounding variables, such as age, gender, and income, to assess
whether accounting for these factors changes the estimated association.

The reason why I pick age, gender, and income as confounding variables
is that they may be associated with both BMI and diabetes status. Age
can affect the risk of diabetes and BMI due to age-related change of
metabolism. Higher income may provide better access to healthcare
resources and healthier food , which may influence both BMI and diabetes
diagnosis. Gender may be associated with both BMI and diabetes due to
difference of hormone.

## Data Provenance

The data comes from the `NHANES` data in the R package `NHANES`. This is
survey data collected by the US National Center for Health Statistics
(NCHS). `NHANES` includes 10000 rows of data resampled from the
`NHANESraw` to reduce oversampling effects and 77 variables for the
2009-2010 and 2011-2012 sample years.

Relevant documentations:

- [NHANES website](https://www.cdc.gov/nchs/nhanes/index.html)

- [Package
  `NHANES`](https://cran.r-project.org/web/packages/NHANES/refman/NHANES.html)

## Data Preparation

### Checking Repeated IDs

I subset the dataset to the target age group, adults aged 40 and older.
There are 2879 unique participants with 4541 records, indicating that
some records with the same ID may be different from one or more
variables. Thus, I need to check whether these differences involve the
variables needed for the analysis. As the proposal stated, I use BMI as
the exposure variable, diabetes as the outcome variable, age, income and
gender as potential confounders. Thus, I need to check if records with
these variables are repeated under the same ID. After checking this, I
find that all records under the same ID have identical values for these
variables.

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
diabetes, and lower median income. After excluding these records, the
remaining sample may be younger and have a lower percentage of diabetes,
raising concerns about potential selection bias.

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
those with observed income. Only the percentage of male has difference,
which is lower. Records with and without missing income have similar
characteristics, but this does not confirm that income is missing
completely at random.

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

After analyzing the missing values, I decided to use records with
complete information for all variables instead of multiple imputation.
This approach uses observed values without estimating missing values.
However, excluding incomplete records may introduce selection bias
because participants with missing data may have different values from
those with completed records. After dropping missing values, the final
dataset has 4111 records.

Code

``` r

full_data <- analysis_needed %>%
  filter(!is.na(BMI), !is.na(Diabetes), !is.na(Age), !is.na(Gender), !is.na(HHIncomeMid))
nrow(full_data)
```

    [1] 4111

## Descriptive Statistics

### Table: Characteristics of Adults Aged 40 and Older by Diabetes Status

From this table, we can see that participants with diabetes has higher
mean BMI, mean age, percentage of male and lower median income.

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

### Figure: BMI Distribution By Diabetes Status Among Adults Aged 40 and Older

The boxplot shows that the group with diabetes has a higher median BMI
and a larger IQR than the group without diabetes. However, the BMI
distributions overlap substantially, and both groups have BMI outliers.
The substantial overlap suggests that BMI cannot clearly distinguish
between participants with and without diabetes.

Code

``` r

library(ggplot2)
ggplot(full_data, aes(x = Diabetes, y = BMI, fill = Diabetes)) +
  geom_boxplot(width = 0.5, outlier.alpha = 0.5) +
  scale_fill_manual(values = c("No" = "red", "Yes" = "pink"))+
  labs(
    x = "Diabetes Status",
    y = "BMI(kg/m^2)",
    title = "BMI by Diabetes Status") +
  theme_minimal()
```

![](Association-between-BMI-and-Diabetes-Status-Among-Adults-Aged-40-and-Older_files/figure-html/unnamed-chunk-8-1.png)

### Figure: Diabetes Prevalence by BMI Group Among Adults Aged 40 and Older

In this plot, diabetes prevalence increases when BMI is increasing, from
approximately 6% to approximately 42%. This suggests the positive
association between Diabetes status and BMI.

Code

``` r

bmi_g <- full_data %>%
  mutate(BMI_group = cut(BMI, breaks = c(-Inf, 20, 25, 30, 35, 40, Inf), 
                         labels = c("<=20", "20~25", "25~30", "30~35", "35~40", ">40"))) %>%
  group_by(BMI_group) %>%
  summarise(n = n(),percentage_diabetes = mean(Diabetes == "Yes") * 100 )

ggplot(bmi_g, aes(x = BMI_group, y = percentage_diabetes, group = 1)) +
  geom_line(color = "purple") +
  geom_point(color = "yellow", size = 3) +
  labs(
    title = "Diabetes Prevalence by BMI Group",
    x = "BMI Group(kg/m^2)",
    y = "Diabetes Percentage(%)"
  ) +
  theme_minimal()
```

![](Association-between-BMI-and-Diabetes-Status-Among-Adults-Aged-40-and-Older_files/figure-html/unnamed-chunk-9-1.png)

## Analysis and Findings

I use logistic regression to examine the association between BMI and
Diabetes. The first model includes BMI only. The second model adjusts
for age, gender, and household income.

In the unadjusted model, each 1-unit increase in BMI is associated with
9.1% higher odds of diabetes. After adjustment, each 1-unit increase in
BMI is associated with approximately 10% higher odds of diabetes. These
show that higher BMI is associated with higher odds of diabetes, even
after adjusting the potential confounding variables. Adjusting for these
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
adjusting for potential confouding variables, including age, gender, and
income, each 1-unit increase in BMI is associated with approximately 10%
higher odds of diagnosed diabetes. Adjustment makes little difference to
the estimated association.

## Limitations

1.  Excluding records with missing values may introduce selection bias
    if participants with missing data differ from those included in the
    analysis

2.  This is a cross-sectional analysis, so it cannot determine whether
    higher BMI causes diabetes.

3.  Some participants appear more than once in the dataset. Although
    participants have the same values for the selected variables under
    the same ID, repeated records do not represent independence.
    Repeated records from the same participant do not provide
    independent information. Treating them as independent may
    underestimate standard errors and produce confidence intervals that
    are too narrow.

## References

Narayan, K. M. V., James P. Boyle, Theodore J. Thompson, Edward W.
Gregg, and David F. Williamson. 2007. “Effect of BMI on Lifetime Risk
for Diabetes in the u.s.” *Diabetes Care* 30 (6): 1562–66.
<https://doi.org/10.2337/dc06-2544>.
