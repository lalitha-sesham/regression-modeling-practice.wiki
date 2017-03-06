## Introduction
**Boston Housing dataset** was taken from the StatLib library which is maintained at Carnegie Mellon University. It was created by “Harrison, D. and Rubinfeld, D.L.”, for studying impact of clean air on House value.

This dataset reports the median value of owner-occupied homes in about 500 U.S. census tracts in the Boston area, together with several variables which might help to explain the variation in median value across tracts.

The "Census Tract" is an area roughly equivalent to a neighborhood established by the Bureau of Census for analyzing populations. They generally encompass a population between 2,500 to 8,000 people.

**This data set has 506 rows of data with 14 attributes.** There are no missing values in the data.

## Data Collection Procedure

As mentioned, dataset reports the median value of owner-occupied homes in about 500 U.S. census tracts in the Boston area.
Most of the variables, including house value were extracted from 1970 U.S. Census data.




## Research Question
As part of my research, I’m interested in seeing the correlation between house value  and

a) Proximity from schools, employment centres  
b) Pollution levels and
c) Social status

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
AGE  |  proportion of owner-occupied units built prior to 1940
