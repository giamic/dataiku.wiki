For studying the goodness of fit of the various models I have used the F-score, defined as
F = 2TP / (2TP+FP+FN)
where TP are true positives, FP false positives, FN false negatives, and TN true negatives (not used for the F-score). In this situation, I think it is a better measure then the accuracy (TP+TN/all): since the result is positive in just 6.2% of cases, an algorithm that predicts always negative will have a 93.8% accuracy but a 0 F-score. Therefore, the F-score is a better measure, for we wouldn't consider such an algorithm a good one.

This are the results of the fit:
* rpart: F-score on the learn set = 0.506, F-score on the test set = 0.512
* C50: F-score on the learn set = 0.582, F-score on the test set = 0.539
* randomForest: F-score on the learn set = 0.147, F-score on the test set = 0.116
* logistic regression, all non-NAs variables: F-score on the learn set = 0.529, F-score on the test set = 0.529
* logistic regression, chosen variables: F-score on the learn set = 0.458, F-score on the test set = 0.276
* neural network: it was too slow.

Notes: 
1. For simplicity, all the fitting functions are called with default parameters. Of course, I don't exclude the possibility of fine-tuning. 
2. The random forest package does not deal well with NAs; since the preliminary audit showed that the variables containing NAs are not very important, I removed their columns altogether. However the performance of the random forest algorithm is very poor. At the moment, I don't know why.
3. I have done two logistic regression, one with all columns not containing NAs and the other with a heavy reparametrization (see source code for details). This has been done on the basis of the audit, simply looking at the results of the plot. Judging from the F-scores, I have more or less found everything that is important in the train set, while using a largely reduced number of parameters. However, the behavior on the test set is not nearly as good. More work would be required to understand why, but probably the number of parameters I have set is not sufficient. Maybe a more efficient way would have been to reparametrize in larger bins all the categorical variables that lead to similar results (an example is given by the column HHDFMX containing a detailed description of the role of the person in the family: there are 38 categories, many of which are for young children below 18, that could easily be regrouped in a single bin). I think that this alternative approach is actually a cleaner way of doing what I have done during this exercise.