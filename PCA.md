# Principal Component Analysis
Reducing dimensionality of data using linear transformations in variables (translation and rotation in coordinate space).

Can define shifts as a new origin point, and shifted axes by vectors of the new axes. PCA will also give which direction controls the most variance (the Principal Component). The Principal Component retains the most information possible while compressing the data.

Also useful as an unsupervised algorithm in its own right. 

## Measurable vs. Latent Features

Measurable features are directly measurable, but there may be qualities that are hidden or hard to measure that properly capture variance, PCA can create variables that can better represent these latent qualities.

## When to use PCA

 - Finding latent features
 - Dimensionality reduction (for visualizing higher dimensional data)
   - Reduce noise
 - Make other algorithms (regression, classification) work better b/c fewer inputs (eigenfaces)
 
## Image Recognition
PCA is useful in vision applications because it reduces the number of dimensions from the number of pixels to a more manageable number. Unfortunately the latent features discovered by PCA don't necessarily translate to human-readable features (2 eyes, point nose, etc...). Testing out PCA on the Labelled Faces in the Wild dataset reveals that the accuracy of predictions follows an arc with the number of components. With a greater than optimal number of components, the facial classification model will overfit and accuracy decrease.