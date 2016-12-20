# Decision Trees
*A very popular supervised classification algorithm*

Attempts to maximize information gain:

> information gain = entropy (parent) - [weighted average] entropy (children)

Entropy = 0 when all observations are in the same class

## Parameters

### Minimum samples split
`min_samples_split` is the number of samples at which to stop splitting nodes in order to prevent overfitting.

## Bias-Variance Tradeoff

*bias* algorithm is underfitted

*variance* algorithm is overfitted. 

## Strengths and weaknesses

### Strengths

Easy to use, graphically interpretable
Can build bigger classifiers out of decision trees using "ensemble methods"

### Limitations

Prone to overfitting, especially with lots of features