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

a) Proximity from schools, employment centres  (DIS, RAD)
b) Pollution levels and (NOX, INDUS, ZN)
c) Social status (LSTAT )
d) Number of Rooms (RM)
e) Proportion of houses built before 1940, in the tract (AGE)

My hypothesis is that AGE,LSTAT, DIS,RAD, NOX, INDUS,ZN are negatively correlated to house value where as RM is positively correlated.

## Model Building and Evaluation

Using Ordinary Least Squares functionality in  statsmodels formulas api module, a simple regression model is built.

### Python Code
I've placed the python code [**here**](https://github.com/lalitha-sesham/regression-modeling-practice/blob/master/scripts/BostonHousing_Reg-wk3-solution.ipynb)


### Model Summary.

Initially, univariate Regression models are built for NOX, INDUS, ZN, and all of them together

Independent Variables | R-squared
----------------------|--------------
NOX  |  0.183
INDUS  |  0.234
ZN  |  0.13
NOX,INDUS,ZN  |  0.253

![Pollution Levels Model summary](https://github.com/lalitha-sesham/regression-modeling-practice/blob/master/scripts/NOX_INDUS_ZN_summary.JPG)

From above model summary, it is observed that the variable INDUS is a confounding variable for NOX. This seems to be logical as it is generally observed that NOX levels do increase with industries presence.
From Durbin Watson value, it can be inferred that NOX , INDUS, ZN are highly correlated.

Then, a linear regression model is built by including all available features.
![Model summary](https://github.com/lalitha-sesham/regression-modeling-practice/blob/master/scripts/LR_all_summary.JPG)

This model gave R2 value of 0.75 . That means it could only explain 75% of the variation in the output.
Here is the qq plot for this model.
![qq plot](https://github.com/lalitha-sesham/regression-modeling-practice/blob/master/scripts/LR_all_qqplot.JPG)

Looking at the qq plot, there seems to be a non linear relation between target variable and some of the features.

So, added new feature AGE_L, a logarithmic function of AGE, and rebuilt the model. This has increased the Rsquared value to 0.921 . Here is the model summary.
![NonLinear Model Summary](https://github.com/lalitha-sesham/regression-modeling-practice/blob/master/scripts/non_linear_regression_summary.JPG)

qq plot and regression summary plots are shown below. qq plot seems to be almost inline with theoretical quantiles.

![qqplot](https://github.com/lalitha-sesham/regression-modeling-practice/blob/master/scripts/qq_plot_nonlinear.JPG)

Looking at the p-values of the features, removed PTRATIO, NOX, INDUS and rebuilt the model.
R squared value has reduced slightly to 0.915. However this reduction is negligible. So, this is considered as the final model. 

Given below are the final model summary (containing coefficient values and R2 value), qq plot, residual and Leverage plots.

![Final Model summary](https://github.com/lalitha-sesham/regression-modeling-practice/blob/master/scripts/final_model_summary.JPG)
![Final qq plot](https://github.com/lalitha-sesham/regression-modeling-practice/blob/master/scripts/final_qq.JPG)

Residual plot seems to be okay with no outliers beyond 2.5 times standard deviation.
![Residual Plot](https://github.com/lalitha-sesham/regression-modeling-practice/blob/master/scripts/ResidualPlot.JPG)
![Leverage Plot](https://github.com/lalitha-sesham/regression-modeling-practice/blob/master/scripts/LeveragePlot.JPG)

**Summary**

From beta coefficients, it is seen that there is a positive correlation between MEDV and RM, ZN. Whereas a negative correlation between MEDV and DIS. These are supporting my hypothesis.

However CRIM, LSTAT seem to have positive correlation which contradicts observation from  scatter plots of individual features. 
  
Looking at Leverage plot it is noticed that there are some outliers. 
Further, partial regression plots are drawn (can be seen in python notebook), which confirm  that indeed outliers were causing this positive correlation b/w CRIM, LSTAT and house value.


However, RAD doesnt show any clear correlaion with house value. 
AGE_L is showing positive correlation.(might be because of log function) 

