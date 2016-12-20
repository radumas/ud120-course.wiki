# Decision Trees
*A very popular supervised classification algorithm*

Attempts to maximize information gain:

> information gain = entropy (parent) - [weighted average] entropy (children)

Entropy = 0 when all observations are in the same class

## Parameters

### Minimum samples split
`min_samples_split` is the number of samples at which to stop splitting nodes in order to prevent overfitting.