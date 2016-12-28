This wiki contains notes from Udacity's ud120: Intro to Machine Learning course. It will start with the final slide, which ties the entire course together:  

![](wiki/tying.png)

The rest of this page provides a high-level summary of each topic covered in the course, in a logical order that is different from the order they're taught in the course.

## Data processing

[**Feature Scaling**](wiki/Feature-Scaling): normalizing a variable's values by the range of that variable. This is critical for algorithms that compute distances across multiple variables (e.g. [K-Nearest Neighbours Classification](wiki/Classification#k-nearest-neighours))

[**Text Learning**](wiki/Text-Learning): techniques to turn words into numbers, so the algorithms below can actually process them.

[**Feature Selection**](wiki/Feature-Selection): reducing dimensionality by selecting only variables that capture the most variance.

[**Identifying Outliers**](wiki/Outliers): particularly important in [regression](wiki/Regression) because of their effect on slopes, but bugs/outrageous values in the data will also affect other algorithms. 

## Supervised Learning
Supervised learning involves training algorithms to predict a target variable, which can be discrete (classification) or continuous (regression). Because of the distinction between target variable and input (independent) variables, it is possible to split the data into training and test datasets in order to validate the accuracy of models on unseen data.

### Discrete Target Variable: Classification

Classifiers introduced in this course:

 - [**naive bayes**](wiki/Classification#naive-bayes)
 - [**support vector machines**](wiki/Classification#svm)
 - [**decision trees**](wiki/Classification#decision-trees)
 - [**k-nearest neighours**](wiki/Classification#k-nearest-neighours)
 - [**AdaBoost**](wiki/Classification#adaboost)
 - [**Random Forests**](wiki/Classification#random-forests)
 

### Continuous Target Variable: Regression

Models attempting to predict continuous variables are called [**regressions**](wiki/Regression), only ordinary least-squares was covered in the course. Since they can have such a biasing effect on regression results, it is important to deal with [**outliers**](wiki/Outliers).

## Unsupervised Learning
For these algorithms there is no target variable to validate results on. These can be used for dimensionality reduction, data exploration, and, in the case of Clustering, classification. 

### Clustering
[**Clustering**](wiki/Clustering) groups data together into classes without knowing the clusters a priori (only k-means was covered in lectures).


### PCA 
[**Principal Component Analysis**](wiki/PCA) reduces dimensions of data by taking a linear transformation of a group of variables. 

## Evaluation & validation

[**Validation**](wiki/Validation) explains the importance of splitting into training and test data sets.

[**Evaluation Metrics**](wiki/Evaluation-Metrics) covers measures for determining how well a model performs.
