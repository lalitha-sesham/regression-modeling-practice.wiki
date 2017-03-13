## Introduction
Boston Housing dataset reports the median value of owner-occupied homes in about 500 U.S. census tracts in the Boston area, together with several variables which might help to explain the variation in median value across tracts.

The "Census Tract" is an area roughly equivalent to a neighborhood established by the Bureau of Census for analyzing populations. They generally encompass a population between 2,500 to 8,000 people.

**This data set has 506 rows of data with 14 attributes.** There are no missing values in the data.

## Hypothesis

As part of current assignment, I’m interested in seeing the correlation between house value in a tract and  proportion of owner-occupied units in that tract, which were built prior to 1940

My hypothesis is that they are negatively correlated.

## Feature selection
Out of 14 available features, 1 response variable  and 1 explanatory variables  are considered for further study.

**Response variable**

Variable | Significance
---------|--------------
MDEV  |  Median value of owner-occupied homes in $1000’s

**Explanatory Variables**  

Variable | Significance
---------|--------------
AGE  |  proportion of owner-occupied units built prior to 1940


**Model Buiding and Evaluation**

Using Ordinary Least Squares functionality in  statsmodels formulas api module, a simple regression model is built.

### Python Code
I've placed the python code [here](https://github.com/lalitha-sesham/regression-modeling-practice/blob/master/scripts/BostonHousing_Reg-wk2.ipynb)


### Model Summary.

`OLS regression model for the association between % of units built prior to 1940 and house value`
                            `OLS Regression Results                            `
`==============================================================================`
`Dep. Variable:                    AGE   R-squared:                       0.142`
`Model:                            OLS   Adj. R-squared:                  0.140`
`Method:                 Least Squares   F-statistic:                     83.48`
`Date:                Mon, 13 Mar 2017   Prob (F-statistic):           1.57e-18`
`Time:                        21:27:39   Log-Likelihood:                -2367.5`
`No. Observations:                 506   AIC:                             4739.`
`Df Residuals:                     504   BIC:                             4747.`
`Df Model:                           1                                         `
`Covariance Type:            nonrobust                                         `
`==============================================================================`
                 `coef    std err          t      P>|t|      [95.0% Conf. Int.]`
`------------------------------------------------------------------------------`
`Intercept     25.9964      3.073      8.460      0.000        19.959    32.033`
`MEDV          -1.1537      0.126     -9.137      0.000        -1.402    -0.906`
`==============================================================================`
`Omnibus:                       19.086   Durbin-Watson:                   0.460`
`Prob(Omnibus):                  0.000   Jarque-Bera (JB):               17.357`
`Skew:                          -0.394   Prob(JB):                     0.000170`
`Kurtosis:                       2.551   Cond. No.                         64.5`
`==============================================================================`


From summary, it is observed that p-value is < 0.01 and hence we can infer that AGE ( proportion of units built prior to 1940) and  MEDV (house value) are statistically highly correlated.

R-squared value of 0.142 indicates that 14.2 % of MEDV variation is explained by the variable AGE

