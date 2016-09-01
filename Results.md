For studying the goodness of fit of the various models I have used the F-score, defined as
F = 2TP / (2TP+FP+FN)
where TP are true positives, FP false positives, FN false negatives, and TN true negatives (not used for the F-score). In this situation, I think it is a better measure then the accuracy (TP+TN/all): since the result is positive in just 6.2% of cases, an algorithm that predicts always negative will have a 93.8% accuracy but a 0 F-score. Therefore, the F-score is a better measure, for we wouldn't consider such an algorithm a good one.

This are the results of the fit:
* rpart: F-score on the learn set = 0.506, F-score on the test set = 0.512
* C50: F-score on the learn set = 0.582, F-score on the test set = 0.539
* randomForest: F-score on the learn set = 0.147, F-score on the test set = 0.116
* logistic regression, all non-NAs variables: F-score on the learn set = 0.458, F-score on the test set = 0.276
* logistic regression, chosen variables: F-score on the learn set = 0.458, F-score on the test set = 0.276
* neural network: it was too slow.

Notes: 
For simplicity, all the fitting functions are called with default parameters. Of course, I don't exclude the possibility of fine-tuning. 
The random forest package does not deal well with NAs; since the preliminary audit showed that the variables containing NAs are not very important, I removed their columns altogether.
The logistic regression has undergone a heavy reparametrization (see source code for details). This has been done on the basis of the audit, simply looking at the results of the plot. Certainly it can be done better, but I wanted to check if I understood more or less correctly what are the important parameters. The summary of the calculation shows that everything I chose is important.