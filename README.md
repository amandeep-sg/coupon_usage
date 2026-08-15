# In Vehicle Coupon Usage

The study is to understand the differances between those who will accept and regect the in vehicle coupon based on

1. Demographics ex. does income affect coupon acceptance?
2. Consumption ex. does frequent coffee drinking affect coupon acceptance?
3. Situation ex. does distance of the resturant affect coupon acceptance?

The data for this analysis is downloaded from UC Irvine Machine Learning Repository. It consists of 12,685 observations and 25 features. Out of 25 features, one (names Y) is the target variable indicating whether the coupon was accepted or rejected. Remaining 24 features are independent variables.

    Dataset: In-Vehicle Coupon Recommendation [Dataset]. (2017). UCI Machine Learning Repository. https://doi.org/10.24432/C5GS4P.

# Feature Engineering

We will explore each of the 25 features and check for missing values, outliers, and data types. We will also create new features if needed.

## Missing Values

The followng table shows the count of missing value for each feature. The feature with the missing values are shown in red. From the following table it is clear that car feature is of no use as 99% of the observations are empty. Thus it is logical to remove this feature from the dataset.

For other features, we will try to fill them with plusible values infered from the data

| Feature Name         |                  Missing value count | Feature Name      |                Missing value count |
| :------------------- | -----------------------------------: | :---------------- | ---------------------------------: |
| destination          |                                    0 | passanger         |                                  0 |
| weather              |                                    0 | temperature       |                                  0 |
| time                 |                                    0 | coupon            |                                  0 |
| expiration           |                                    0 | gender            |                                  0 |
| age                  |                                    0 | maritalStatus     |                                  0 |
| has_children         |                                    0 | education         |                                  0 |
| occupation           |                                    0 | income            |                                  0 |
| car                  | <span style="color:red">12576</span> | Bar               | <span style="color:red">107</span> |
| CoffeeHouse          |   <span style="color:red">217</span> | CarryAway         | <span style="color:red">151</span> |
| RestaurantLessThan20 |   <span style="color:red">130</span> | Restaurant20To50  | <span style="color:red">189</span> |
| toCoupon_GEQ5min     |                                    0 | toCoupon_GEQ15min |                                  0 |
| toCoupon_GEQ25min    |                                    0 | direction_same    |                                  0 |
| direction_opp        |                                    0 | Y                 |                                  0 |

### Nullity Matrix

We have take the 5 variables (dropping out car) for generating the nullity matrix. The nullity matrix will help us determine if there a relationship of missingness between these variables. The following heatmap shows the relationship and the observations are

- All correlations are positive and relatively low. When one is missing, the other has slightly more likely to be missing.
- Bar and ResturantLessThan20 share a correlation of .35 (Highest among all) and Bar and CarryAway share a correlation of .32 (Second Highest). However, the number of records are approximately 1% of the overall data set. Hence, it is not a cause of concern.
- Absence of negative correlation means that situaton doesnot exist where missing data in one variable is replaced by data in another

![nullity matrix heatmap](plots/nullity_corr_heatmap.png)

### Strategy To Replace Missing Values

Since **CoffeeHouse** is least correlated with other variables, we will fill the missing values with its mode. For other variables, we will fill the missing values with mode of particular groups example, group the data by **CoffeeHouse** and fill the missing values of **ResturantLessThan20** based on the mode of **ResturantLessThan20** for that particular group.

## Data Transformation

### age transformed to age_range

On carefully observing the **age** variable of type integer, we can see that it the data is collected in the categorical form and not on a integer scale. Hence, used the following mapping and created a new variable **age_range** of type string.

|     age | age_range |
| ------: | --------: |
| below21 |  21 minus |
|      21 |  21 to 25 |
|      26 |  26 to 30 |
|      31 |  31 to 35 |
|      36 |  36 to 40 |
|      41 |  41 to 45 |
|      46 |  46 to 50 |
|  50plus |   50 plus |

## Data Irregularities

### Student & Unemployed people

The respondents who have mentioned their occupation as students or unemployed have reported their incomes which logically doesnot make sense. Even if a student is working under a professor or on campus, the income of more than #30,000 is unreasonable hign. In total, there are 3454 cases which is 27% of the dataset.

The following two countplot show the number of students and unemployed people who have reported income in different categories

![Income discrepancy countplot](plots/income_discrepancy_countplot.png)

Such issues can arrise due to following reasons

- The close analysis of the scale used for measuring income show that the scale is not well defined. Forexample, a category of **no_income** should have been added, which is missing.
- The respondents would have casually filled the form without any second thought or intended to miss report the income.

Since it is not possible to infer correct income bracket for these people, we will not be using income variable for analysis.

# Exploratory Data Analysis

Our goal is to explore the variations in coupon acceptance based on demographis, consumption and behaviour. Before we dive into the details, the following count plot of coupon accepted (target variable, Y) shows that, more number of people have accepted the coupon.

![Coupon accepted count plot](plots/coupon_accepted_countplot.png)

## Demographis

In this section we will visualise the following demographic variables to build an understanding of the data

- Gender
- Age
- Marital Status
- Has Children
- Education
- Occupation
