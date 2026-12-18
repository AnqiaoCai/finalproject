# Association between water exposure type and the number of illness

## Abstract

A review found an association between gastrointestinal symptoms and
recreational water quality among swimmers([Prüss 1998](#ref-Pruss1998)).
This motivates me to explore water-related illnesses more broadly and
examine whether water exposure type is associated with the number of
illnesses per outbreak.

This projects shows that the number of illnesses per outbreak differs
across water exposure types. Drinking water has a higher estimated mean
number of illnesses per outbreak than the other exposures. Excluding the
largest outbreak reduces these differences, but the direction does not
be changed. This suggests that the largest outbreak strongly influences
the magnitude of the estimated differences.

## Objectives

**Research Question:** How is water exposure type associated with the
number of illness?

The objective of this analysis is to examine whether water exposure type
is associated with the number of illnesses per reported waterborne
disease outbreak in the United States.

## Data Provenance

The data comes from Centers for Disease Control and Prevention (CDC).
For this analysis, I use this CDC data on waterborne illness from the
`finalproject` R package. It is stored in the `waterborne.rda` in the
`finalproject` package. It is stored as a list with 66713 records,
covering years 1971-2023.

Relevant Resource: The data originally from NORS(National outbreak
reporting system), which was published on
[Data.CDC.gov](https://data.cdc.gov/)

## Data Preparation

To start the data preparation process, I combine the elements within the
list into a data frame containing 66713 records and 23 variables.

Code

``` r

data("waterborne", package = "finalproject")
library(dplyr)
```

    Attaching package: 'dplyr'

    The following objects are masked from 'package:stats':

        filter, lag

    The following objects are masked from 'package:base':

        intersect, setdiff, setequal, union

Code

``` r

waterborne_data <- bind_rows(waterborne)
dim(waterborne_data)
```

    [1] 66713    23

After checking the primary mode of the dataframe, I find that there are
6 types of modes. Since the objective of the project is to discover the
association between water exposure type and number of illness, I
restrict the data to the records with the primary mode recorded as
“Water.” The resulting data frame includes 3106 records.

Code

``` r

table(waterborne_data$primary_mode)
```

                                       Animal contact
                                                  655
    Environmental contamination other than food/water
                                                  132
                                                 Food
                                                24729
                                Indeterminate/unknown
                                                 5677
                                     Person-to-person
                                                32414
                                                Water
                                                 3106 

Code

``` r

water_data <- waterborne_data %>% filter(primary_mode == "Water")
nrow(water_data)
```

    [1] 3106

There are no missing values for the exposure variable, water_exposure
and the outcome variable, illnesses.

Code

``` r

colSums(is.na(water_data[, c("water_exposure", "illnesses")]))
```

    water_exposure      illnesses
                 0              0 

I convert water exposure type to a factor and the number of illnesses to
a numeric variable. There is still no missing values after converting
the variable.

Code

``` r

water_data <- water_data %>%
  mutate(
    water_exposure = factor(water_exposure),
    illnesses = as.numeric(illnesses))
colSums(is.na(water_data[, c("water_exposure", "illnesses")]))
```

    water_exposure      illnesses
                 0              0 

## Descriptive Statistics

### Table 1. Characteristics of Waterborne Disease Outbreaks by Water Exposure Type

Drinking water has the most reported outbreaks (1,256), followed by
treated recreational water (1,085). Drinking water has the highest mean
number of illnesses per outbreak (467.21), but its median is only 14.
The largest reported outbreak in this group has 403,000 illnesses. This
suggests that a small number of very large outbreaks raise the mean.

Code

``` r

water_data %>%
  group_by(water_exposure) %>%
  summarise(
    n = n(),
    mean_illnesses = mean(illnesses, na.rm = TRUE),
    median_illnesses = median(illnesses, na.rm = TRUE),
    max_illnesses = max(illnesses, na.rm = TRUE)
  ) %>%
  arrange(desc(n))
```

    # A tibble: 10 × 5
       water_exposure                n mean_illnesses median_illnesses max_illnesses
       <fct>                     <int>          <dbl>            <dbl>         <dbl>
     1 Drinking water             1256         467.                 14        403000
     2 Recreational water -- tr…  1085          44.5                 8          5697
     3 Recreational water -- un…   361          40.9                10          1341
     4 Undetermined water          192           7.97                3           182
     5 Other/Environmental water   180          17.0                 7           121
     6 Drinking water;Recreatio…    14           2.36                2             4
     7 Drinking water;Other/Env…    11           2.45                2             4
     8 Drinking water;Undetermi…     5           6                   4            15
     9 Other/Environmental wate…     1          15                  15            15
    10 Recreational water -- tr…     1          19                  19            19

### Table 2. Ten largest Waterborne Disease Outbreaks by Number of Illness

Among the 10 largest outbreaks, eight of them are drinking water and two
of them are treated recreational water. The largest is a drinking water
outbreak recorded in Wisconsin in 1993, with 403,000 illnesses, far more
than the other outbreaks listed.

Code

``` r

water_data %>%
  arrange(desc(illnesses)) %>%
  dplyr::select(year, state, water_exposure,illnesses) %>%
  head(10)
```

    # A tibble: 10 × 4
       year  state        water_exposure                illnesses
       <chr> <chr>        <fct>                             <dbl>
     1 1993  Wisconsin    Drinking water                   403000
     2 1987  Georgia      Drinking water                    13000
     3 1983  Pennsylvania Drinking water                    11400
     4 1991  Puerto Rico  Drinking water                     9847
     5 1980  Texas        Drinking water                     8000
     6 2007  Utah         Recreational water -- treated      5697
     7 1995  Georgia      Recreational water -- treated      5449
     8 1975  Pennsylvania Drinking water                     5000
     9 1978  Colorado     Drinking water                     5000
    10 1987  Multistate   Drinking water                     5000

### Figure 1. Distribution of Outbreak Size by Water Exposure Type on a Log10(Illnesses + 1) Scale

I plot log10(illnesses + 1) to imrove the visualization because the
number of illnesses per outbreak vary greatly, has extremely large value
and skewed to the right. I also add 1 to adjust the 0 values.

The boxplots show that the number of illnesses per outbreak varies
across water exposure types. Drinking water has the highest median
number of illnesses and includes the largest outbreak. Some water
exposure categories contain only one outbreak, so they are a single line
instead of a box.

Code

``` r

library(ggplot2)

ggplot(water_data, aes(x = water_exposure, y = log10(illnesses + 1))) +
  geom_boxplot(fill = "lightblue") +
  coord_flip() +
  labs(
    x = "Water exposure type",
    y = "log10(Number of illnesses + 1)",
    title = "Outbreak Size by Water Exposure Type"
  ) +
  theme_minimal()
```

![](Association-between-water-exposure-type-and-the-number-of-illness_files/figure-html/unnamed-chunk-7-1.png)

## Analysis and Findings

### Negative Binomial Regression

I use negative binomial regression to examine the association between
water exposure type and the number of illnesses per outbreak. The reason
why I use the model is that negative binomial allows the variance to
exceed the mean. This is suitable for the data used in this analysis,
since it has the large variation in the outcome variable shown in the
descriptive statistics.

I use drinking water as the reference group and exponentiate the
coefficients to obtain ratios of expected illness counts, with 95%
confidence intervals.

Compared with drinking water, the expected number of illnesses per
outbreak is lower for treated recreational water (ratio = 0.095),
untreated recreational water (0.088), other/environmental water (0.036),
and undetermined water (0.017). Take one as an example. The expected
number of illnesses per outbreak in the treated recreational water group
is approximately 9.5% of that in the drinking water group.

Code

``` r

library(MASS)
```

    Attaching package: 'MASS'

    The following object is masked from 'package:dplyr':

        select

Code

``` r

water_data$water_exposure <- relevel( water_data$water_exposure, ref = "Drinking water")
model_water <- glm.nb( illnesses ~ water_exposure, data = water_data)
summary(model_water)
```

    Call:
    glm.nb(formula = illnesses ~ water_exposure, data = water_data,
        init.theta = 0.3221769274, link = log)

    Coefficients:
                                                                                Estimate
    (Intercept)                                                                  6.14679
    water_exposureDrinking water;Other/Environmental water                      -5.24884
    water_exposureDrinking water;Recreational water -- treated                  -5.28934
    water_exposureDrinking water;Undetermined water                             -4.35503
    water_exposureOther/Environmental water                                     -3.31227
    water_exposureOther/Environmental water;Recreational water -- treated       -3.43874
    water_exposureRecreational water -- treated                                 -2.35122
    water_exposureRecreational water -- treated;Recreational water -- untreated -3.20235
    water_exposureRecreational water -- untreated                               -2.43545
    water_exposureUndetermined water                                            -4.07061
                                                                                Std. Error
    (Intercept)                                                                    0.04973
    water_exposureDrinking water;Other/Environmental water                         0.56717
    water_exposureDrinking water;Recreational water -- treated                     0.50446
    water_exposureDrinking water;Undetermined water                                0.81030
    water_exposureOther/Environmental water                                        0.14157
    water_exposureOther/Environmental water;Recreational water -- treated          1.78130
    water_exposureRecreational water -- treated                                    0.07317
    water_exposureRecreational water -- treated;Recreational water -- untreated    1.77735
    water_exposureRecreational water -- untreated                                  0.10554
    water_exposureUndetermined water                                               0.13890
                                                                                z value
    (Intercept)                                                                 123.606
    water_exposureDrinking water;Other/Environmental water                       -9.254
    water_exposureDrinking water;Recreational water -- treated                  -10.485
    water_exposureDrinking water;Undetermined water                              -5.375
    water_exposureOther/Environmental water                                     -23.396
    water_exposureOther/Environmental water;Recreational water -- treated        -1.930
    water_exposureRecreational water -- treated                                 -32.132
    water_exposureRecreational water -- treated;Recreational water -- untreated  -1.802
    water_exposureRecreational water -- untreated                               -23.076
    water_exposureUndetermined water                                            -29.307
                                                                                Pr(>|z|)
    (Intercept)                                                                  < 2e-16
    water_exposureDrinking water;Other/Environmental water                       < 2e-16
    water_exposureDrinking water;Recreational water -- treated                   < 2e-16
    water_exposureDrinking water;Undetermined water                             7.68e-08
    water_exposureOther/Environmental water                                      < 2e-16
    water_exposureOther/Environmental water;Recreational water -- treated         0.0535
    water_exposureRecreational water -- treated                                  < 2e-16
    water_exposureRecreational water -- treated;Recreational water -- untreated   0.0716
    water_exposureRecreational water -- untreated                                < 2e-16
    water_exposureUndetermined water                                             < 2e-16

    (Intercept)                                                                 ***
    water_exposureDrinking water;Other/Environmental water                      ***
    water_exposureDrinking water;Recreational water -- treated                  ***
    water_exposureDrinking water;Undetermined water                             ***
    water_exposureOther/Environmental water                                     ***
    water_exposureOther/Environmental water;Recreational water -- treated       .
    water_exposureRecreational water -- treated                                 ***
    water_exposureRecreational water -- treated;Recreational water -- untreated .
    water_exposureRecreational water -- untreated                               ***
    water_exposureUndetermined water                                            ***
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    (Dispersion parameter for Negative Binomial(0.3222) family taken to be 1)

        Null deviance: 5706.8  on 3105  degrees of freedom
    Residual deviance: 4105.7  on 3096  degrees of freedom
    AIC: 30275

    Number of Fisher Scoring iterations: 1

                  Theta:  0.32218
              Std. Err.:  0.00657

     2 x log-likelihood:  -30252.69200 

Code

``` r

round(exp(cbind(Ratio = coef(model_water),confint(model_water))),3)
```

    Waiting for profiling to be done...

                                                                                  Ratio
    (Intercept)                                                                 467.213
    water_exposureDrinking water;Other/Environmental water                        0.005
    water_exposureDrinking water;Recreational water -- treated                    0.005
    water_exposureDrinking water;Undetermined water                               0.013
    water_exposureOther/Environmental water                                       0.036
    water_exposureOther/Environmental water;Recreational water -- treated         0.032
    water_exposureRecreational water -- treated                                   0.095
    water_exposureRecreational water -- treated;Recreational water -- untreated   0.041
    water_exposureRecreational water -- untreated                                 0.088
    water_exposureUndetermined water                                              0.017
                                                                                  2.5 %
    (Intercept)                                                                 424.485
    water_exposureDrinking water;Other/Environmental water                        0.002
    water_exposureDrinking water;Recreational water -- treated                    0.002
    water_exposureDrinking water;Undetermined water                               0.004
    water_exposureOther/Environmental water                                       0.028
    water_exposureOther/Environmental water;Recreational water -- treated         0.003
    water_exposureRecreational water -- treated                                   0.083
    water_exposureRecreational water -- treated;Recreational water -- untreated   0.004
    water_exposureRecreational water -- untreated                                 0.071
    water_exposureUndetermined water                                              0.013
                                                                                 97.5 %
    (Intercept)                                                                 515.874
    water_exposureDrinking water;Other/Environmental water                        0.019
    water_exposureDrinking water;Recreational water -- treated                    0.016
    water_exposureDrinking water;Undetermined water                               0.104
    water_exposureOther/Environmental water                                       0.049
    water_exposureOther/Environmental water;Recreational water -- treated        34.253
    water_exposureRecreational water -- treated                                   0.110
    water_exposureRecreational water -- treated;Recreational water -- untreated  43.292
    water_exposureRecreational water -- untreated                                 0.108
    water_exposureUndetermined water                                              0.023

### Sensitivity Analysis

I conduct a sensitivity analysis because the largest outbreak, with
403,000 illnesses, may strongly influence the results. I exclude this
outbreak and repeat the negative binomial regression to examine how the
estimates change.

After excluding the largest outbreak, the estimated mean number of
illnesses per drinking water outbreak decreases from 467.21 to 146.47.
The mean ratio for treated recreational water increases from 0.095 to
0.304. These show that the largest outbreak strongly influences the
estimated differences.

Code

``` r

water_sensitivity <- water_data %>% filter(illnesses < max(illnesses, na.rm = TRUE))

nrow(water_sensitivity)
```

    [1] 3105

Code

``` r

model_sensitivity <- MASS::glm.nb( illnesses ~ water_exposure, data = water_sensitivity)
round(exp(cbind(Ratio = coef(model_sensitivity),confint(model_sensitivity))),3)
```

    Waiting for profiling to be done...

                                                                                  Ratio
    (Intercept)                                                                 146.470
    water_exposureDrinking water;Other/Environmental water                        0.017
    water_exposureDrinking water;Recreational water -- treated                    0.016
    water_exposureDrinking water;Undetermined water                               0.041
    water_exposureOther/Environmental water                                       0.116
    water_exposureOther/Environmental water;Recreational water -- treated         0.102
    water_exposureRecreational water -- treated                                   0.304
    water_exposureRecreational water -- treated;Recreational water -- untreated   0.130
    water_exposureRecreational water -- untreated                                 0.279
    water_exposureUndetermined water                                              0.054
                                                                                  2.5 %
    (Intercept)                                                                 134.378
    water_exposureDrinking water;Other/Environmental water                        0.007
    water_exposureDrinking water;Recreational water -- treated                    0.007
    water_exposureDrinking water;Undetermined water                               0.012
    water_exposureOther/Environmental water                                       0.091
    water_exposureOther/Environmental water;Recreational water -- treated         0.012
    water_exposureRecreational water -- treated                                   0.267
    water_exposureRecreational water -- treated;Recreational water -- untreated   0.015
    water_exposureRecreational water -- untreated                                 0.233
    water_exposureUndetermined water                                              0.043
                                                                                 97.5 %
    (Intercept)                                                                 160.055
    water_exposureDrinking water;Other/Environmental water                        0.053
    water_exposureDrinking water;Recreational water -- treated                    0.044
    water_exposureDrinking water;Undetermined water                               0.252
    water_exposureOther/Environmental water                                       0.150
    water_exposureOther/Environmental water;Recreational water -- treated        33.582
    water_exposureRecreational water -- treated                                   0.346
    water_exposureRecreational water -- treated;Recreational water -- untreated  42.419
    water_exposureRecreational water -- untreated                                 0.337
    water_exposureUndetermined water                                              0.070

## Conclusion

The number of illnesses per outbreak differs across water exposure
types. Water exposure type is associated with the number of illnesses
per outbreak. Drinking water has a higher estimated mean number of
illnesses per outbreak than the other exposures. Excluding the largest
outbreak reduces these differences, but the direction does not be
changed. This suggests that the largest outbreak strongly influences the
magnitude of the estimated differences. These findings describe the
number of illnesses per outbreak instead of the individual risk of
illness.

## Limitations

1.  Some exposure categories contain very few records. Their estimates
    depend entirely on that single event and may not represent other
    outbreaks with the same exposure type.

2.  The model does not adjust for other factors, such as year and
    location, which may affect the number of illnesses per outbreak.
    Controlling these potential confouding variables may help explain
    differences of number of illnesses across water exposure types.

3.  The data do not include the number of people exposed to each water
    exposure type. Therefore, more illnesses per outbreak do not mean
    that a person exposed to that water exposure type is more likely to
    be ill.

4.  The sensitivity analysis shows that largest outbreak strongly
    influences the estimated differences, which influence the analysis
    results.

## AI Disclosure

Model: GPT-6

Prompt: When I draw the boxplot, I find that if I use values of v
directly, the box appear as a flat line. I know it is caused by the
extreme values. Now I need to do data transformation. I have tried log,
the result is good. Is there any better option here?

What I learned: I can also try log10(illnesses), log1p(illnesses),
sqrt(illnesses) and illnesses^(1/3). I choose log10 here since it can
condense ectreme value and suitable for right skewed-data. I also need
to do illnesses+1 since I need to accomnmdate with the 0 value.

## References

Prüss, Annette. 1998. “Review of Epidemiological Studies on Health
Effects from Exposure to Recreational Water.” *International Journal of
Epidemiology* 27 (1): 1–9. <https://doi.org/10.1093/ije/27.1.1>.
