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

### Occupation transformation

Careful observation of the following table show that occupation was not harmonised. Following mapping table was used to harmonised the occupation

| Given Value                               | New Value                  |
| :---------------------------------------- | :------------------------- |
| Unemployed                                | unemployed                 |
| Architecture & Engineering                | arhitect or engineer       |
| Student                                   | student                    |
| Education&Training&Library                | Education                  |
| Healthcare Support                        | healthcare                 |
| Healthcare Practitioners & Technical      | healthcare                 |
| Sales & Related                           | sales & marketing          |
| Management                                | management                 |
| Arts Design Entertainment Sports & Media  | mass media                 |
| Computer & Mathematical                   | mathematician              |
| Life Physical Social Science              | fitness & wellness         |
| Personal Care & Service                   | fitness & wellness         |
| Community & Social Services               | social service             |
| Office & Administrative Support           | back office                |
| Construction & Extraction                 | construction & maintenence |
| Legal                                     | professional services      |
| Retired                                   | retired                    |
| Installation Maintenance & Repair         | construction & maintenence |
| Transportation & Material Moving          | Logistic & fleet operator  |
| Business & Financial                      | management                 |
| Protective Service                        | security                   |
| Food Preparation & Serving Related        | culinary                   |
| Production Occupations                    | manufacturing              |
| Building & Grounds Cleaning & Maintenance | construction & maintenence |
| Farming Fishing & Forestry                | agriculturist              |

### Distance to claim

In the data set we have three variables related to the distance to claim the coupon. These variables are:

1. **toCoupon_GEQ5min**: 5 minutes or more
2. **toCoupon_GEQ15min**: 15 minutes or more
3. **toCoupon_GEQ25min**: 25 minutes or more

The goal was to club this information into one categorical variable, named 'distance_to_claim' which can help in analysis. The variable is created using the following logic:

```
if toCoupon_GEQ25min == 1, then '25 min'
else if toCoupon_GEQ15min == 1, then '15 min'
else '5 min'
```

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

We have created the following 3 graphs for all he variables to understand the patterns

1. Countplot: Gives us the count of records for each variable (univariate plot)
2. Barplot: Gives us the coupon acceptance ratio for each variable (bivariate plot)
3. Barplot with hue: Gives us the coupon acceptance ratio for each variable based on coupon type (multivariate plot)

## Demographis

In this section we will visualise the following demographic variables to build an understanding of the data

- Gender
- Age
- Marital Status
- Has Children
- Education
- Occupation

### Gender

The obeservation are as follow

- Female respondents are marginally higher than male respondents
- Coupon acceptance ratio is marginally higher in male than females
- CarryAway and ResturantLessThan20 category coupons has the highest coupon acceptance ratio among both males and females.

![Gender](plots/gender.png)

### Age Range

The observations are as follow

- The highest number of respondents are in the age group of 21-25, 26-30 and 31-35
- The coupon acceptance ratio is highest among individuals individuals less than 21 year old. And as the age increase, acceptance ratio starts to decrease
- CarryAway and ResturantLessThan20 category coupons are equally popular among all age groups, with acceptance ratio of more than 70%. In addition, individuals age less than 21 also have equaly high acceptance ratio for CoffeeHouse coupon category in addition to other two.

![Age range](plots/age_range.png)

### Marital Status

The observations are as follow

- Single and Married individuals are highest in number
- Coupon acceptance ratio is highest for single individuals (greater than 60%) and lowest among widowed (less than 50%)
- CarryAway and ResturantLessThan20 category coupons have highest acceptance ratio among all categories. However, bar coupons are also popular with acceptance ratio of more then 50%

![Marital status](plots/marital_status.png)

### Has children

The observations are as follow

- Individuals with no children are higher in number than individuals with children
- Coupon acceptance ratio is higher for individuals with no children than individuals with children. Howeverm the delta is marginal.
- CarryAway and ResturantLessThan20 category coupons have highest acceptance ratio among all coupon categories. Bar coupons is relatively popular among respondents with no children, however the acceptance ratio of bar coupons for them is also less than 50%.

![Has children](plots/has_child.png)

### Education

The obsevations are as follow

- More than 95% of the individuals are high school graduate and above
- Acceptance ratio is highest among individuals with no formal education (less than high school)
- CarryAway and ResturantLessThan20 are popular coupon categories based on acceptance ratio. Bar coupons are exceptionally popular among individuals with no formal education (less than high school) in comparison to others

![Education](plots/education.png)

### Occupation

The observations are as follow

- Most of the individuals are either students or unemployed. Followed by individuals from mathemetics and management fields
- Coupon acceptance ratio is above 50% for all occupations except for individuals working in
  - Legal
  - Social & community service
  - Retired
- CarryAway and ResturantLessThan20 category coupons have highest acceptance ratio among all coupon categories. In addition, coffee house coupons are popular among limited number individuals belonging to following occupation
  - Logistic & Fleet Operators
  - Healthcare professionals
  - Students

![Occupation](plots/occupation.png)

## Comsumption

In this category we will analyse the following variables

- Bar : No of visits to bar per month
- CoffeeHouse : No of visits to coffee house per month
- CarryAway : No of times person visited a carry away stores per month
- RestaurantLessThan20 : No of times person visited per month to a restaurant with a bill of less than $20 per person
- Restaurant20To50 : No of times person visited per month to a restaurant with a bill of between $20 and $50 per person

### Bar visits per month

The observations are as follow

- Very few individuals visit bar more than 8 times a month
- The coupon acceptance ratio is higher(above 60%) who visit bar 1-3 and 4-8 times a month
- Bar coupons are more popular among individuals who visit bar atleast once a month

![Bar visits per month](plots/bar_visits_per_month.png)

### Coffee house visits per month

The observations are as follow

- People who never visit coffee house have significantly lower coupon acceptance ratio (less than 50%) in comparison to others
- CarryAway and ResturantLessThan20 category cupons are quite popular. In addition, coffee house coupons are also popular among people who visit coffee house atleast once a month

![Coffee house visits per month](plots/coffee_house_visits_per_month.png)

### Carry away store visits per month

The observations are as follow

- Most of the individual visit carry away store atleast
- CarryAway and ResturantLessThan20 category coupons are populare based on acceptance ratio among individuals who never visit carry away stores

![Carry away store visits per month](plots/carryAway_store_visits_per_month.png)

### Resturants visits per month, costing less than 20 per person

The observations are as follow

- Most respondents visit resturant costing less than 20 per person, 1-3 times a month
- Individuals who never visit or barely visit resturant has shown interest in resturant coupons basis acceptence ratio (greater than 50%)

![Resturant visits per month costing less than 20 per person](plots/resturants_less_than_20.png)

### Resturant visits per month, costing between 20 to 50 per person

The observations are as follow

- As the number of monthly visit to resturants increase, the coupon acceptance ratio also increases signigicantly. A further drill down shows that the acceptance ratio of cupons of category carry away and resturant less than 20 remains fairly consistent, however, the acceptance ratio of other categories increase with increase in visits.
- People who visit resturanct more then 8 time a month have more than 60% coupon acceptance ratio across all category of coupons

![Resturant visits per month costing b/w 20 to 50](plots/resturants_bw_20_to_50.png)

## Situational

In this section we will analyse the following list of variables

- destination
- passanger
- weather
- temperature
- time
- expiration
- distance_to_claim
- driving_direction

### Destination

The observations are as follow

- Most of the respondents were not travelling to anyplace urgent
- Coupon acceptance ratio is highest (greater than 60%) for individuals who are not traveling to anyplace urgent.
- Coupons of Carry Away and resturants <20 are generally popular among all. Carry Away coupons are more popular among those who are travelling back to home.

![Destination](plots/destination.png)

### Passanger

Observations are following

- Coupon acceptance ratio is highest for those traveling with friends. Followed by those who are travelling with partnrs
- People traveling with friends have show interest in bar based on acceptance ratio. Whereas people travelling with kids do not prefer the bar coupons
- Carry Away store and Resturant less than 20 coupons are populare among all the groups based on acceptance ratio.

![Passanges](plots/passanger.png)

### Weather

- People travelling in sunny weathe have higher coupon acceptance ration than those travelling in snowy and rainy weather
- Carry Away store coupons remains the prefered choice, with more than 60% acceptance ratio irrespective of weather

![Weather](plots/weather.png)

### Temperature

- Carry Away store coupons has acceptance ratio above 70% irrespective of temprature.
- As the temperature increases resturannt coupon acceptance ratio also increases

![Temperature](plots/temperature.png)

### Time

The observations are as follow

- The coupon acceptance ratio is highest at the time of lunch
- During lunch and dinner time, carry away store and resturant less than 20 coupons are quite popular
- During breakfast time, coupons of all types except bar coupons have acceptance ratio of more than 60%
- Early morning and late night travellers tend to preffer carry away store coupons based on the acceptance ratio of more than 60%

![Time](plots/time.png)

### Expiration

The observation are as follow

- The acceptance ratio of coupons expiring is drastically lower for once expiring in 2 hours.
- Carry away store coupons and resturant less than 20 coupons are relatively popular in comparison to others for different expiry times

![Coupon Expiration](plots/expiration.png)

### Driving Direction

The observations are as follow

- Whether the facility to avail coupon is in same driving direction or opposite, has no impact on the acceptance ratio

![Driving Direction](plots/driving_direction.png)

### Distance To Claim

The observations are as follow

- As the distanc to claim increases, the acceptance ratio of the coupon start to decrease
- Carry Away store coupon acceptance ratio remains above 70% irrespective of distance to claim.

![Distance to claim](plots/distance_to_claim.png)

## Recommendations based on observations

Well it make sense to run in vehicle coupon distribution program. The overall coupon acceptance ratio is above 50% and can be increased further by following the below recommendations

1. Carry Away store and Resturanct(Costing less than 20 per person) are the most popular coupon categories based on demographics, consumption and situational parameters
2. The notification of the offers should be shared during breakfast, lunch and dinner time to achieve highest acceptance ratio
3. The dirving distance between the current location and the place to avail the coupon should be withing 15 mins of driving.
4. The coupons should have min expiry time of 1 day and should be send to consumers during pleasent weather (suny weather, temperature around 80)
5. Targedted offering of other coupons like coffee houses, bars etc to the existing customers(who visit atleast once a month) will drive higher acceptance ratio

# Feature selection

We have more than 15 features which decide whether a coupon is accepted or not. But using all the 15 features for building the ML model doesnot make sense. It is computationally heavy and will produce a lot of noise. To build a simple naive bayes modes, we need a reduced set of features and will achieve this by greedy selection.

in greedy selection, we started with 1 variable. Found the single variable that gives the highest mean acceptance ratio. Then, we added a second variable, calculated the new mean acceptance ratios. We keep adding the variable to our set of features as long as the mean acceptance ratio increases. We stop when adding variables doesn't improve the metric.

We created two groups

1. Group 1 features: Restaurant20To50, education, time, destination
2. Group 2 features: education, time, gender

Note: We removed Restaurant20To50 as in realworld this is hard to track and this led to group 2

The following table show th comparison between the acceptance ratio of the following two sets of features

| labels | Group 1                                   | Group 2                                   |
| ------ | ----------------------------------------- | ----------------------------------------- |
| chart  | ![Group 1](plots/acceptance_ratio_g1.png) | ![Group 2](plots/acceptance_ratio_g2.png) |
| Count  | 185                                       | 60                                        |
| Mean   | 0.615894                                  | 0.603137                                  |
| Min    | 0.212121                                  | 0.400576                                  |
| 25%    | 0.480519                                  | 0.530254                                  |
| 50%    | 0.613043                                  | 0.603119                                  |
| 75%    | 0.714286                                  | 0.650744                                  |
| Max    | 1                                         | 1                                         |

## Actions

Use the above set of features to build a Naive Bayes model and compare the results to see which one functions better
