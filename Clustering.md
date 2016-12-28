A form of unsupervised learning that groups data together into classes without knowing the clusters a priori. [sklearn](http://scikit-learn.org/stable/modules/clustering.html#clustering) has some pretty solid documentation giving an overview of different clustering methods.

## K-means
Two steps:  

1. Assign
2. Optimize

The algorithm first selects `k` random starter points and assigns points that are closer to each point as a cluster. Next the algorithm moves each center in order to minimize the sum of distances. The algorithm iterates over these two steps until the square of the distances is minimized.

Initial placement of centroids is random and very important. 

### Important parameters:

**n_clusters:** *Number of clusters* (requires a priori knowledge of data)

**max_iter** *Max number of iterations*

**n_init**: *Number of initializations to try* (default=10) before finding a solution

### Limitations of k-means:
Because k-means is a *hill-climbing algorithm*, the result is **dependent on initial conditions**. 