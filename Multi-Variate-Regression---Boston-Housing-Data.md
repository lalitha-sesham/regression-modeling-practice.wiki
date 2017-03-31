## Introduction
Boston Housing dataset reports the median value of owner-occupied homes in about 500 U.S. census tracts in the Boston area, together with several variables which might help to explain the variation in median value across tracts.

The "Census Tract" is an area roughly equivalent to a neighborhood established by the Bureau of Census for analyzing populations. They generally encompass a population between 2,500 to 8,000 people.

**This data set has 506 rows of data with 14 attributes.** There are no missing values in the data.

## Feature selection
Out of 14 available features, 1 response variable  and 8 explanatory variables  are considered for further study.

**Response variable**

Variable | Significance
---------|--------------
MDEV  |  Median value of owner-occupied homes in $1000’s

**Explanatory Variables**  

Variable | Significance
---------|--------------
NOX  |  nitric oxides concentration (parts per 10 million)
RAD  |  index of accessibility to radial highways
CHAS  |  Charles River dummy variable (= 1 if tract bounds river; 0 otherwise)
DIS  |  weighted distances to five Boston employment centres
PTRATIO  |  pupil-teacher ratio by town
LSTAT  |  % lower status of the population
RM  |  average number of rooms per dwelling
ZN  |  proportion of residential land zoned for lots over 25,000 sq.ft.
INDUS  |  proportion of non-retail business acres per town
AGE  |  proportion of owner-occupied units built prior to 1940
CRIM  |  per capita crime rate by town
TAX  |  full-value property-tax rate per $10,000
B  |  1000(Bk - 0.63)^2 where Bk is the proportion of blacks by town

## Hypothesis

As part of my research, I've built a Multi Variate Regression model to predict House value in a given tract based on features like

a) Proximity from schools, employment centres  
b) Pollution levels and
c) Social status
d) Number of Rooms
e) Proportion of houses built before 1940, in the tract 

##Model Buiding and Evaluation

Using Ordinary Least Squares functionality in  statsmodels formulas api module, a simple regression model is built.

### Python Code
I've placed the python code [**here**](https://github.com/lalitha-sesham/regression-modeling-practice/blob/master/scripts/BostonHousing_Reg-wk3-solution.ipynb)


### Model Summary.

From scatter plots, it is observed that 
1. Avg Number of 


![Model summary](https://github.com/lalitha-sesham/regression-modeling-practice/blob/master/summary.JPG)

From summary, it is observed that p-value is < 0.01 and hence we can infer that AGE ( proportion of units built prior to 1940) and  MEDV (house value) are statistically highly correlated.

R-squared value of 0.142 indicates that 14.2 % of MEDV variation is explained by the variable AGE

