# Feature Selection

## Beware of bugs!
Always be skeptical of results.
100% accuracy should always make you suspicious. Extraordinary claims require extraordinary proof.

## Getting rid of features
Reasons for deleting:
 - noisy
 - overfitting
 - highly correlated
 - slowing down training/testing of model
 
Features are not necessarily information! They are clues to information. 

## Univariate Feature Selection in `sklearn.feature_selection`
SelectPercentile and SelectKBest

## Over/under fitting (again)
With more features, comes the risk of overfitting, and losing generalizability of the model. There is a tradeoff between training accuracy, and the power on test data. There are ways to automate this.

### Regularization in Regression
Algorithms e.g. LASSO Regression, to optimize number of features in regressions. 