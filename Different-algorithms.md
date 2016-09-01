This is a list of the different algorithms that I have tried and why.

## Decision trees (rpart and C50)
In the decision trees, at every step, the algorithm asks a crucial question, whose answer helps to determine the probability of predicting the result. I don't know exactly the details of the two different algorithms, but it seems to me that they differ in the way the question is chosen: rpart chooses the one that minimizes some chi-square test, while C50 the one that minimizes the information entropy.

This algorithms are very fast and need very little preparation. They can be launched directly on the initial data without any preprocessing, they dealt very well with NA values, and they provide an insight on what is the most important variable from a statistic point of view. I think that they could be a good candidate for a very rough first insight, especially in this case where categorical variables are much more important than numerical ones.

## Random forests (randomForest)
Random forests derive from decision trees, but instead of creating one huge trees with all the data and all the parameters they take small random sets of both then aggregate the results. A similar algorithm (that I haven't tested) is the tree bagging, where only the training set is randomly selected and not the classifying parameters.

The advantage of random forests is to reduce overfitting and to generally increase the quality of the prediction, even if they require more computational power.

## Logistic regression (glm)
Logistic regression is a completely different kind of algorithm. Given a certain set of numerical parameters and a formula that links them to the result, it trains the coefficients of the formula. 

It is very useful since it gives a high control on the results, providing the final coefficients and their error estimation. It can also deal with categorical variables via dummy variables, but my feeling is that it is more efficient when analytical expressions are involved. With respect to decision trees, it requires more attention in the preprocessing because of the NA values and because it is generally slower.

## Neural networks (neuralnet)
A sort of gigantic logistic regression in which there are intermediate hidden levels that allow for unusual combinations of the initial variables, that need not be linearly connected to the results anymore. They are typically used for image recognition etcetera.

I tried to implement it with the same formula as the logistic regression but the computational time exploded.