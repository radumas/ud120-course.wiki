# Support Vector Machines
*Another classifying algorithm, despite being invented by a Russian, it is remarkably popular.*

Takes input data and tries to separate them by a line/surface that tries to maximize distance between the surface and the closests points in the point clouds (the margins). If the surface was too close to one cluster, then the surface would be vulnerable to noise in the data. SVM first tries to classify all points correctly, and then maximize the margin. Though, actually, SVMs can tolerate some outliers.

## Non-linear Classification: the Kernel Trick
SVM contains "kernels" that will change the inputs from not-linearly separable data to higher dimensional spaces that will be linearly separable. The `sklearn` library has a number of common kernels including Support Vector Classifier (SVC).

## Parameters

### The Kernel
*(see above)*

### C
Controls the tradeoff between a smooth decision boundary and classifying training points correctly. Risk that classifying everything correctly overfits the data, and thus reduces generalisability. 

### Gamma 
Kernel coefficient for rbf, poly, and sigmoid kernels. 

## Strengths and Weaknesses

### Strength
- Work well in complicated domains with clear margin of separation.

### Weaknesses 

- Training time is cubic, so won't work well with large datasets

- Doesn't deal well with lots of noise 