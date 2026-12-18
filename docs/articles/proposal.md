# proposal

## Project 1 (Data: NHANES data from the NHANES package)

### 1. Research Question

Is BMI associated with diabetes status among adults aged 40 and older?

### 2. Motivation

A study mentioned that BMI is a powerful and modifiable risk factor for
diabetes([Narayan et al. 2007](#ref-Narayan2007)). This suggests that
BMI is a useful indicator for identifying people at higher risk of
diabetes. This motivates me to explore the relationship between BMI and
diabetes status among adults aged 40 and older using NHANES data. The
result of this study may be helpful for diabetes screening and
prevention.

### 3. Unit of Analysis and population

**Unit of Analysis:** Individual within the US National Center for
Health Statistics survey

**Population:** Adults aged 40 and older in the US

### 4. Exposure Variable

**Definition:** BMI: Body mass index (weight/height2 in kg/m2). It is a
measure of weight relative to height. It is used to assess weight status
and screen for underweight, overweight, and obesity. BMI is an
inexpensive and fast tool for tracking weight trends among large
populations.

**How to code it:** It is a continuous variable so I will use its
original numerical values. I will examine the percentage and pattern of
missing BMI values before deciding whether to exclude participants with
missing BMI or use multiple imputation.

### 5. Outcome Variable

**Definition:** Diabetes: Study participant told by a doctor or health
professional that they have diabetes, indicating whether the participant
has diabetes or not

**Variable Type:** Binary categorical variable

**How to code it:** Yes = 1 (diagnosed diabetes), No = 0 (not diagnosed
diabetes). I will examine the percentage and pattern of missing Diabetes
values before deciding whether to exclude participants with missing
Diabetes or use multiple imputation.

### 6. Confounders

**Age:** Age can affect the risk of diabetes and BMI due to age-related
change of metabolism

**Income:** Higher income may provide better access to healthcare
resources and healthier food , which may influence both BMI and diabetes
risk.

**Gender:** Gender may be associated with both BMI and diabetes due to
difference of hormone

## Project 2 (Data: CDC data on waterborne illnesses)

### 1. Research Question

How is water exposure type associated with the number of illness?

### 2. Motivation

A review found an association between gastrointestinal symptoms and
recreational water quality among swimmers([Prüss 1998](#ref-Pruss1998)).
This motivates me to explore water-related illnesses more broadly and
examine whether water exposure type is associated with the number of
illnesses per outbreak.

### 3. Unit of Analysis and population

**Unit of Analysis:** Individual waterborne disease event

**Population:** Waterbrone disease events in the US

### 4. Exposure Variable

**Definition:** water_exposure: Types of water, including drinking
water, Other/environmental water and undetermined water

**How to code it:** It is a categorical variable so I will use its
original categorical values and treat it as a factor. I will examine the
percentage and pattern of missing water exposure type before deciding
whether to exclude

### 5. Outcome Variable

**Definition:** illnesses: introducing the number of illnesses of the
disease event

**Variable Type:** Discrete numerical variable

**How to code it:** I will use its original numerical values. I will
examine the percentage and pattern of missing illnesses before deciding
whether to exclude

### 6. Confounders

**Geography(State):** Different areas may have different water condition
and the overall environmental conditions, which may affect the water
exposure type and number of illnesses

**Time(Month):** In different months, the environmental factors, such as
weather, and human factors, such as daily activities, will be changes,
which may affect the water exposure type and number of illnesses

## AI disclosure

AI Disclosure: Model: GPT-6

Prompt: From a statistical perspective, how BMI is calculated? How can I
use the dataset to examine whether dividing by height squared reduces
the association between weight and height?

What I learned: I learned that dividing weight by height squared is
intended to reduce the dependence of weight on height. To examine
whether this adjustment is effective in my dataset, I can compare the
correlations of weight, weight divided by height, and BMI. This is the
reason why I choose BMI instead of weight as an explanatory variable
since BMI is less dependent of height.

AI Disclosure: Model: GPT-6

Prompt: How can I assess whether missing BMI values are randomly
distributed across participants? How can I know if I need to exclude
missing values directly or use multiple imputation?

What I learned: Directly excluding participants with missing BMI may
introduce bias. I will check the percentage of missing values and
compare age, sex, and diabetes status between participants with and
without missing BMI. If missingness can be explained by observed
variables, I will consider multiple imputation. If missingness is
limited and the two groups are similar, I will consider excluding
participants with missing BMI.

AI Disclosure: Model: GPT-6

Prompt: For the waterborne dataset, I am thinking about two options. One
is discovering relationship between water exposure and illness. The
other one is discovering relationship between water type and illness.
What are the advantages and limitations of each option in terms of
public health relevance and statistical analysis? What should I examine
in the dataset before selecting an explanatory variable?

What I learned: Having more exposure categories does not necessarily
make a variable more appropriate for analysis. I examined the categories
and frequency distributions of both variables. I chose water exposure
type because I was more interested in how different ways people are
exposed to water are associated with the number of illnesses, rather
than focusing on the type of water itself.

### References

Narayan, K. M. V., James P. Boyle, Theodore J. Thompson, Edward W.
Gregg, and David F. Williamson. 2007. “Effect of BMI on Lifetime Risk
for Diabetes in the u.s.” *Diabetes Care* 30 (6): 1562–66.
<https://doi.org/10.2337/dc06-2544>.

Prüss, Annette. 1998. “Review of Epidemiological Studies on Health
Effects from Exposure to Recreational Water.” *International Journal of
Epidemiology* 27 (1): 1–9. <https://doi.org/10.1093/ije/27.1.1>.
