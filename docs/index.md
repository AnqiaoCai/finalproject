# BST260 Final Project - Erica Cai

Hello Everyone! This is my final project for BST260. Here I will
introduce my project to you!

This project explores two public health questions using NHANES and CDC
waterborne data. The first vignette is to investigate the association
between BMI and diabetes status among adults aged 40 and older. The
second vignette is to examine the association between water exposure
type and the number of illnesses per outbreak.

## Vignette 1: Association between BMI and Diabetes Status Among Adults Aged 40 and Older

### Objective

**Research Question:** Is BMI associated with diabetes status among
adults aged 40 and older?

This analysis aims to examine the association between BMI and diabetes
status among adults aged 40 and older using the `NHANES` dataset. I will
compare the association before and after adjusting for potential
confounding variables, such as age, gender, and income, to assess
whether accounting for these factors changes the estimated association.

### Outcomes

Among adults aged 40 and older, higher BMI is associated with higher
odds of diagnosed diabetes. Each 1-unit increase in BMI is associated
with approximately 10% higher odds after adjusting for age, gender, and
income, with little change from the unadjusted estimate. These findings
describe an association rather than a causal relationship.

![Diabetes prevalence by BMI group](reference/figures/bmi_plot.png)

Diabetes prevalence by BMI group

## Vignette 2: Association between water exposure type and the number of illness

## Objectives

**Research Question:** How is water exposure type associated with the
number of illness?

The objective of this analysis is to examine whether water exposure type
is associated with the number of illnesses per reported waterborne
disease outbreak in the United States.

### Outcomes

Drinking water outbreaks have a higher estimated mean number of
illnesses than other water exposure categories. Excluding the largest
outbreak reduces these differences, but their direction remains
unchanged. These findings describe outbreak size rather than individual
risk of illness.

![Outbreak size by water exposure type](reference/figures/water.png)

Outbreak size by water exposure type
