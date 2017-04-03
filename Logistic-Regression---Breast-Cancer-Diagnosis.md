## Introduction
For Logistic Regression case study, I've chosen **Wisconsin Diagnostic Breast Cancer** data set from UCI open data repository. (https://archive.ics.uci.edu/ml/machine-learning-databases/breast-cancer-wisconsin/) 

This data set has 569  rows with 32 features (ID, diagnosis, 30 real-valued input features)
**Target Variable** is **Diagnosis (M = malignant, B = benign)** 

**Input Features (3-32)**
Ten real-valued features are computed for each cell nucleus:

	a) radius (mean of distances from center to points on the perimeter)
	b) texture (standard deviation of gray-scale values)
	c) perimeter
	d) area
	e) smoothness (local variation in radius lengths)
	f) compactness (perimeter^2 / area - 1.0)
	g) concavity (severity of concave portions of the contour)
	h) concave points (number of concave portions of the contour)
	i) symmetry 
	j) fractal dimension ("coastline approximation" - 1)

The mean, standard error, and "worst" or largest (mean of the three largest values) of these features were computed for each image, resulting in 30 features.  

For instance, field 3 is Mean Radius, field 13 is Radius SE, field 23 is Worst Radius.

There are no Missing attribute values.

## Hypothesis

Predicting whether a tumor is malignant or Benign, given 30 features listed above. 


##Model Buiding and Evaluation

Using Ordinary Least Squares functionality in  statsmodels formulas api module, a simple regression model is built.

### Python Code
I've placed the python code [**here**](https://github.com/lalitha-sesham/regression-modeling-practice/blob/master/scripts/Logistic_Reg-wk4-solution.ipynb)


### Model Summary.
Initially created a model was created with all features. 
Then, Based on p-values, 12 features were filtered ( Mean , Standard error and Largest value for each of the 4 features TEXTURE,AREA,CONCAVE,SMOOTHNESS ).  These are used in final logistic regression model.


### Results Summary

Final model has R2 value of 0.9131.

Given below are the p-values , 95% confidence intervals and odds ratios.

`Logistic regression model `

`Optimization terminated successfully.`

         `Current function value: 0.057369`

         `Iterations 12`

                           `Logit Regression Results       
                    `
`==============================================================================`

`Dep. Variable:                 RESULT   No. Observations:                  569`

`Model:                          Logit   Df Residuals:                      556`

`Method:                           MLE   Df Model:                           12`

`Date:                Mon, 03 Apr 2017   Pseudo R-squ.:                  0.9131`

`Time:                        01:25:02   Log-Likelihood:                -32.643`

`converged:                       True   LL-Null:                       -375.72`

                                        `LLR p-value:                4.051e-139`

`=================================================================================`

                    `coef    std err          z      P>|z|      [95.0% Conf. Int.]`

`---------------------------------------------------------------------------------`

`Intercept         1.8741      0.807      2.321      0.020         0.292     3.457`

`TEXTURE_MN       -0.4278      1.046     -0.409      0.682        -2.478     1.622`

`AREA_MN          -4.1119      3.503     -1.174      0.240       -10.977     2.753`

`SMOOTHNESS_MN    -0.6237      0.921     -0.677      0.498        -2.428     1.181`

`CONCAVE_MN        2.0667      1.646      1.256      0.209        -1.159     5.292`

`TEXTURE_SE       -1.3055      0.892     -1.463      0.143        -3.054     0.443`

`AREA_SE           8.5655      2.597      3.298      0.001         3.475    13.656`

`SMOOTHNESS_SE     0.3031      0.826      0.367      0.714        -1.315     1.921`

`CONCAVE_SE       -0.7966      1.426     -0.559      0.576        -3.592     1.999`

`TEXTURE_L         3.2849      1.464      2.244      0.025         0.416     6.154`

`AREA_L            9.5017      5.131      1.852      0.064        -0.555    19.559`

`SMOOTHNESS_L      1.3429      1.122      1.197      0.231        -0.856     3.542`

`CONCAVE_L         2.8480      1.948      1.462      0.144        -0.970     6.666`

`=================================================================================`



### Odds Ratios
|               |   |
|---------------|----------|
| Intercept     | 6.515172 |
| TEXTURE_MN    | 0.65192  |
| AREA_MN       | 0.016376 |
| SMOOTHNESS_MN | 0.535937 |
| CONCAVE_MN    | 7.898563 |
| TEXTURE_SE    | 0.271023 |
| AREA_SE       | 5247.456 |
| SMOOTHNESS_SE | 1.354028 |
| CONCAVE_SE    | 0.450856 |
| TEXTURE_L     | 26.70711 |
| AREA_L        | 13382.55 |
| SMOOTHNESS_L  | 3.83014  |
| CONCAVE_L     | 17.25294 |



###Model summary

|               | LowerCI  | Upper CI | p-value | Odds Ratio |
|---------------|----------|----------|---------|------------|
| Intercept     | 1.338633 | 31.70957 | 0.02    | 6.515172   |
| TEXTURE_MN    | 0.08395  | 5.062517 | 0.682   | 0.65192    |
| AREA_MN       | 0.000017 | 15.69436 | 0.24    | 0.016376   |
| SMOOTHNESS_MN | 0.088178 | 3.257385 | 0.498   | 0.535937   |
| CONCAVE_MN    | 0.313858 | 198.7754 | 0.209   | 7.898563   |
| TEXTURE_SE    | 0.047147 | 1.557973 | 0.143   | 0.271023   |
| AREA_SE       | 32.29055 | 852751.1 | 0.001   | 5247.456   |
| SMOOTHNESS_SE | 0.268423 | 6.830229 | 0.714   | 1.354028   |
| CONCAVE_SE    | 0.027543 | 7.380093 | 0.576   | 0.450856   |
| TEXTURE_L     | 1.515244 | 470.7293 | 0.025   | 26.70711   |
| AREA_L        | 0.573956 | 3.12E+08 | 0.064   | 13382.55   |
| SMOOTHNESS_L  | 0.424978 | 34.51935 | 0.231   | 3.83014    |
| CONCAVE_L     | 0.3792   | 784.9797 | 0.144   | 17.25294   |

From Odds Ratios, it can be seen that AREA_L, AREA_SE, TEXTURE_L, CONCAVE_L and CONCAVE_MN are the most significant features. 

When p-values are also taken into consideration, AREA_SE (p-value 0.001) ,TEXTURE_L are more significant than other attributes.
