# Association between BMI and Diabetes Status Among Adults Aged 40 and Older

## Abstract

A study mentioned that BMI is a powerful and modifiable risk factor for
diabetes([Narayan et al. 2007](#ref-Narayan2007)). This suggests that
BMI is a useful indicator for identifying people at risk of diabetes.
This motivates me to explore the relationship between BMI and diabetes
status among adults aged 40 and older using NHANES data. The result of
this study may be helpful for diabetes screening and prevention.

In the analysis, I use logistic regression to examine the association
between BMI and Diabetes Status. I also compare the results of adjusted
and unadjusted models to find out whether accounting for potential
confounders, including age, gender and income, changes the estimated
association. The results show that higher BMI is associated with higher
odds of diabetes, with little change after adjustment. Each 1-unit
increase in BMI is associated with 8.7% higher odds of diabetes. The OR
changes little after adjusting, from 1.077 to 1.087.

## Objectives

**Research Question:** Is BMI associated with diabetes status among
adults aged 40 and older?

This analysis aims to examine the association between BMI and diabetes
status among adults aged 40 and older with the NHANES dataset. I will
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

The data comes from NHANES data within the NHANES package. This is
survey data collected by the US National Center for Health Statistics
(NCHS). NHANES includes 10000 rows of data resampled from the NHANESraw
to reduce oversampling effects and 77 variables for the 2009-2010 and
2011-2012 sample years.

Relevant documentations:

- [NHANES website](https://www.cdc.gov/nchs/nhanes/index.html)

- [Package
  NHANES](https://cran.r-project.org/web/packages/NHANES/refman/NHANES.html)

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

analysis_needed <- age40 %>% dplyr::select(ID, SurveyYr, BMI, Diabetes, Age, Gender, HHIncomeMid)
checking <- analysis_needed %>% distinct() %>% count(ID, name = "diff_versions")
table(checking$diff_versions)
```

       1
    2879 

Since I will build logistic regression model in the later analysis and
observations need to be independent, I need to do the analysis with the
unique participants only. I drop the repeated records and only keep one
for each participant.

Code

``` r

analysis_needed <- analysis_needed %>% distinct(ID, .keep_all = TRUE)
nrow(analysis_needed)
```

    [1] 2879

### Checking Missing Values

Among the 2879 records, BMI is missing in 36 records (1.25%), diabetes
in 1 records (0.03%), and income in 261 records (9.07%). Age and gender
have no missing values.

Code

``` r

colSums(is.na(analysis_needed))
```

             ID    SurveyYr         BMI    Diabetes         Age      Gender
              0           0          36           1           0           0
    HHIncomeMid
            261 

Code

``` r

round(colMeans(is.na(analysis_needed)) * 100, 2)
```

             ID    SurveyYr         BMI    Diabetes         Age      Gender
           0.00        0.00        1.25        0.03        0.00        0.00
    HHIncomeMid
           9.07 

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
    1 FALSE        2843     58.4         48.3             17.4         50000
    2 TRUE           36     63.2         52.8             22.2         40000

Second, I check the pattern of income missingness. Records with missing
income have similar mean age, mean BMI, and percentage of diabetes to
those with observed income. Only the percentage of male has difference,
which is 3% lower. Records with and without missing income have similar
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
    1 FALSE           2618     58.4     29.2         48.6             17.4
    2 TRUE             261     59.2     28.9         45.2             17.7

After analyzing the missing values, I decided to drop records with
missing values instead of multiple imputation. The reason is that the
portion of missing value is relatively small and somes records have
similar characteristics with and without missing values. The approach
also uses observed values and no need to estimate missing values.
However, excluding incomplete records may introduce selection bias
because participants with missing data may have different values from
those with completed records. After dropping missing values, the final
dataset has 2585 records.

Code

``` r

full_data <- analysis_needed %>%
  filter(!is.na(BMI), !is.na(Diabetes), !is.na(Age), !is.na(Gender), !is.na(HHIncomeMid))
nrow(full_data)
```

    [1] 2585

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
    1 No        2136     28.6     57.3         47.8         50000
    2 Yes        449     32.1     63.2         52.1         40000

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

![](Association-between-BMI-and-Diabetes-Status-Among-Adults-Aged-40-and-Older_files/figure-html/unnamed-chunk-9-1.png)

### Figure: Diabetes Prevalence by BMI Group Among Adults Aged 40 and Older

In this plot, diabetes prevalence increases when BMI is increasing, from
approximately 3% to approximately 42%. This suggests the positive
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

![](Association-between-BMI-and-Diabetes-Status-Among-Adults-Aged-40-and-Older_files/figure-html/unnamed-chunk-10-1.png)

## Analysis and Findings

I use logistic regression to examine the association between BMI and
Diabetes. The first model includes BMI only. The second model adjusts
for age, gender, and household income.

In the unadjusted model, each 1-unit increase in BMI is associated with
7.7% higher odds of diabetes(OR = 1.077, 95% CI:1.061-1.93). After
adjustment, each 1-unit increase in BMI is associated with approximately
8.7% higher odds of diabetes(OR = 1.087, 95% CI: 1.070-1.104). These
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
    (Intercept) 0.022 0.014  0.036
    BMI         1.077 1.061  1.093

Code

``` r

round(exp(cbind(OR = coef(model2), confint(model2))), 3)
```

    Waiting for profiling to be done...

                   OR 2.5 % 97.5 %
    (Intercept) 0.002 0.001  0.004
    BMI         1.087 1.070  1.104
    Age         1.043 1.034  1.053
    Gendermale  1.512 1.215  1.884
    HHIncomeMid 1.000 1.000  1.000

## Conclusion

Among adults aged 40 and older in this dataset, higher BMI is associated
with higher odds of diabetes. In the unadjusted model, each 1-unit
increase in BMI is associated with 7.7% higher odds of diabetes. After
adjusting for potential confouding variables, including age, gender, and
income, each 1-unit increase in BMI is associated with approximately
8.7% higher odds of diagnosed diabetes. Adjustment only slighty changed
the estimated association.

## Limitations

1.  Excluding records with missing values may introduce selection bias
    if participants with missing data differ from those included in the
    analysis

2.  This is a cross-sectional analysis, so it cannot determine whether
    higher BMI causes diabetes.

3.  Although the model has adjusted for three potential confounders,
    including income, gender and age, other variables, such as physical
    activity and alcohol, may also affect the estimated association.
    Thus, the confounding effect still exists.

## References

Narayan, K. M. V., James P. Boyle, Theodore J. Thompson, Edward W.
Gregg, and David F. Williamson. 2007. “Effect of BMI on Lifetime Risk
for Diabetes in the u.s.” *Diabetes Care* 30 (6): 1562–66.
<https://doi.org/10.2337/dc06-2544>.
