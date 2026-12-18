# BST260 Final Project - Erica Cai

Hello! This is my final project for BST260. Here I will introduce my
project to you!

This project explores two public health questions using NHANES and CDC
waterborne data. The first vignette is to investigate the association
between BMI and diabetes status among adults aged 40 and older. The
second vignette is to examine the association between water exposure
types and the number of illnesses per outbreak.

## Vignette 1: Association between BMI and Diabetes Status Among Adults Aged 40 and Older

### Objective

**Research Question:** Is BMI associated with diabetes status among
adults aged 40 and older?

This analysis aims to examine the association between BMI and diabetes
status among adults aged 40 and older using the NHANES dataset. I will
compare the association before and after adjusting for potential
confounding variables, such as age, gender, and income, to assess
whether accounting for these factors changes the estimated association.

### Data Exploration

In this plot, diabetes prevalence increases when BMI is increasing, from
approximately 3% to approximately 42%. This suggests the positive
association between Diabetes status and BMI.

![Diabetes prevalence by BMI group](reference/figures/bmi_plot.png)

Diabetes prevalence by BMI group

### Key findings

Among adults aged 40 and older, higher BMI is associated with higher
odds of diagnosed diabetes. In the unadjusted model, each 1-unit
increase in BMI is associated with 7.7% higher odds of diabetes. After
adjusting for potential confouding variables, including age, gender, and
income, each 1-unit increase in BMI is associated with approximately
8.7% higher odds of diagnosed diabetes. Adjustment only slighty changed
the estimated association.

#### To learn more about the detailed analysis

[Full
Analysis](https://anqiaocai.github.io/finalproject/articles/Association%20between%20BMI%20and%20Diabetes%20Status%20Among%20Adults%20Aged%2040%20and%20Older.html)

#### To learn more about the data source and reference

[Data
source](https://cran.r-project.org/web/packages/NHANES/refman/NHANES.html)

[Reference: Research paper about diabets and
BMI](https://diabetesjournals.org/care/article-abstract/30/6/1562/30745/Effect-of-BMI-on-Lifetime-Risk-for-Diabetes-in-the?redirectedFrom=fulltext)

## Vignette 2: Association between water exposure type and the number of illness

### Objectives

**Research Question:** How is water exposure type associated with the
number of illness?

The objective of this analysis is to examine whether water exposure type
is associated with the number of illnesses per reported waterborne
disease outbreak in the United States.

### Data Exploration

The boxplots show that the number of illnesses per outbreak varies
across water exposure types. Drinking water has the highest median
number of illnesses and includes the largest outbreak.

![Outbreak size by water exposure type](reference/figures/water.png)

Outbreak size by water exposure type

### Key findings

Drinking water outbreaks have a higher estimated mean number of
illnesses than other water exposure categories. Excluding the largest
outbreak reduces these differences, but their direction remains
unchanged. These findings describe outbreak size rather than individual
risk of illness.

#### To learn more about the detailed analysis

[Full
Analysis](https://anqiaocai.github.io/finalproject/articles/Association%20between%20water%20exposure%20type%20and%20the%20number%20of%20illness.html)

#### To learn more about the data source and reference

[Data source](https://data.cdc.gov/)

[Reference: Research paper about gastrointestinal symptoms and
recreational water quality](https://pubmed.ncbi.nlm.nih.gov/9563686/)
